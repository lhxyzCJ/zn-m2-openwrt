# ZN-M2 OpenWrt

[![Build ZN-M2](https://github.com/lhxyzCJ/zn-m2-openwrt/actions/workflows/build.yml/badge.svg)](https://github.com/lhxyzCJ/zn-m2-openwrt/actions/workflows/build.yml)

## 支持设备

兆能 M2 Qualcomm IPQ6000（IPQ6018）

## 上游同步

本仓是补丁覆盖层，不是完整 OpenWrt 树。CI 每次从 `openwrt/openwrt` 的 `main`
拉取最新源码，再应用 `patches/`；`upstream` 输入可填分支/tag/SHA 做可复现构建。

2026-12-20 的验证基准是 `2d24f29baa2b547fe03f7d55e6374b34758cefb6`
（Linux 6.18.68、mac80211 backports 7.2-r22）。该基准已包含：

- Linux 6.18.68 的常规更新，以及 qualcommax 修复 IPQ6018 port 5
  (uniphy1) 在 SGMII 速率下的时钟源选择（4aa9595e80a、0a128f45e7d），
  避免 bootloader 遗留的 RX serdes 时钟导致出向帧损坏/降速；

- IPQ6018 CPRv4/cpufreq 修复：上游把 CPR 控制器默认 disabled，只有 MP5496
  板子才启用；没有 MP5496 的板子（包括 ZN-M2）走只调频路径，不再因为缺
  regulator 卡在 bootloader 频率（本仓只做构建验证，未实机复测调频）；
- 上游 `qca_edma` 用 2 KB RX 分片 + 512 项 fill ring（commit `4bc174377e52`）：
  四个队列的常驻 RX buffer 从约 32 MiB 降到约 4 MiB；另有多队列 RX/TX、
  NAPI/XPS 等独立的上游改动；
- mac80211 backports 7.2-r22：包含 OpenWrt 已回移的 ath11k 修复
  （WMI 越界、泄漏、MCS、重启后 station 计数等），以及同信道 BSS 一起
  做 CAC、station link 跟随 AP 信道、CSA/TTLM 等 mac80211 修复。
- 用户态：hostapd 的 CSA / 20/160 MHz 中心频点 / reload 撞 channel-switch
  修复；dnsmasq 随上游 r21 带入 12 个安全补丁；base-files 保留配置升级的
  bridge 迁移修复。

因此本仓不再保留把 EDMA RX ring 改成 1024 的 `0005` 补丁；上游的 512 + 2 KB
分片更省内存。

## 编译

**GitHub Actions**：fork 本仓 → Actions → Run workflow。

- `mode=firmware`（默认）：编完整固件。构建会拿最终镜像的 `.manifest` 逐项核对
  `configs/zn_m2.config` 里的 `CONFIG_PACKAGE_*=y`，缺一个就失败。
- `mode=packages`：只编同一份 config 选中的包（含 `kmod-nft-queue`），不生成镜像；
  `upstream` 填与固件相同的分支/tag/SHA。仍要编 toolchain + 内核（约 1 小时），
  只是省掉 rootfs/镜像阶段。
- `publish=false`：只上传 Artifact，不创建 Release（实验构建用）。
- `prerelease=true`：先创建 Pre-release，审查后再手动转正式 Latest。

固件产物在 Artifacts（14 天）和 Release（tag `zn-m2-<时间戳>`）；packages 产物是
`zn-m2-packages-<时间戳>.tar.gz`，内含 `bin/packages` 与 `bin/targets/.../packages` 的 `.apk`。
**同一个 Release 里还有 4 个 `.adb` 包索引**（`base/luci/packages/target-packages.adb`），
那才是"能装"的 apk 源——与本机内核同一次构建，kmod 的 vermagic/hash 才匹配。
现网 `/etc/apk/repositories.d/customfeeds.list`（由 router 上 `/root/pkgfeed.sh` 生成）就指向
`releases/download/zn-m2-<时间戳>/*.adb`；只拿 tar.gz 离线装包会缺内核身份校验。

**单独编包的边界**：kmod 依赖 `kernel=6.18.x~<内核 config hash>-r1`（以当前 `main` 为准）。改
`configs/zn_m2.config`（比如刚加 `kmod-nft-queue`）会改 hash，单独编的 kmod 装不进用旧
config 编的固件；签名 key 也每次构建不同。要给现网补包，最稳的是重刷新固件；刷入后如果还要
装额外包，用同一次 firmware 构建产出的 `zn-m2-packages-*.tar.gz`（同 key、同 vermagic）；
镜像没内置该 key 时，装包加 `apk add --allow-untrusted`。

**本地**（在仓库根目录）：

```sh
git clone --depth 1 -b main https://github.com/openwrt/openwrt
sh apply.sh openwrt
cd openwrt
cp ../configs/feeds.conf feeds.conf
./scripts/feeds update -a && ./scripts/feeds install -a
cp ../configs/zn_m2.config .config && make defconfig
export FORCE_UNSAFE_CONFIGURE=1
make -j"$(nproc)" download && make -j"$(nproc)" V=s
```

## 内存相关补丁

- EDMA RX ring/fill buffer 直接跟随上游：`qca_edma` 用 2 KB 分片和 512 项
  fill ring（commit `4bc174377e52`），四个队列常驻 RX buffer 约 4 MiB；
  本仓原来的 `0005`（2048→1024）已删除：它在 cb41505 上已打不上，若按
  512 ring 重做会把上游的 4 MiB 抬回 8 MiB。
- `files/package/kernel/mac80211/patches/ath11k/957-ath11k-smallbuffers-zn-m2.patch`：
  来自 Kwrt `ath11k-smallbuffers` 变体（Ziyang Huang），把 per-pdev 的
  RXDMA buffer ring 4096→1024、monitor buf/dst 4096/2048→128、mon status 1024→512、
  TX completion 32768→2048。这些环在正常 AP 模式下也会分配，是 ath11k 常驻内存的大头。
  本树只给 ZN-M2 用，所以不引入 mac80211 variant，直接改常量；最小环仍有 128 项。
  2026-12-14 修正了 hunk 头行数：此前 `patch` 只应用了 TX completion 一段，
  RXDMA/monitor ring 实际没有缩小；修正后 5 个常量全部生效。
- `files/package/kernel/mac80211/patches/ath11k/980-ath11k-isolate-rxdma-page-frag-caches.patch`：
  来自 OpenWrt PR #27477（未合入，取代 #24254）。给每个 RXDMA ring 独立
  `page_frag_cache`，避免不同 ring/CE 共享 32 KiB page-frag 页导致长生命周期
  缓冲把整页钉住；同时把空 skb 对齐从无效的 `skb_pull()` 改成 `skb_reserve()`。
  PR 在 IPQ9574/QCN9074 444MB（backports 7.2 / 6.18.67）实测空闲
  `MemAvailable` +67.8 MB。编号避开上游 ath11k 补丁序号。
- `files/package/kernel/mac80211/patches/ath11k/981-ath11k-allocate-rxdma-monitor-buffers-lazily.patch`：
  来自 OpenWrt PR #27480（未合入）。`rxdma1_enable` 时不提前灌满
  `rxdma_mon_buf_ring`，改为 monitor 模式启动时按需分配，停止/重启复用。
  在本仓 957 已把 monitor ring 缩到 128 的前提下空闲收益较小，但能避免未启用
  monitor 时的常驻占用；PR 在 444MB 设备实测 +36.8 MB。
- `files/package/kernel/mac80211/patches/subsys/306-mac80211-scale-the-TXQ-memory-limit-with-RAM.patch`：
  来自 OpenWrt PR #25733（未合入）。默认 TXQ `memory_limit` 限制为每个 wiphy
  `min(原默认, totalram/32)`；ZN-M2 `MemTotal` 约 417 MB，VHT radio 上限从
  16 MiB 降到约 13 MiB，压低有线到 Wi-Fi 泛洪时的峰值排队内存。
- 镜像内置 `files/rootfs/etc/init.d/zram`、`rc.d/S15zram` 和
  `sysctl.d/99-zram.conf`：默认按 MemTotal 1:1 建 zram（zstd），
  `vm.swappiness=200`、`vm.page-cluster=0`；与现网 overlay 的配置一致，
  全新刷机也会启用，不依赖升级时保留 overlay。要更保守可在
  `/etc/config/system` 设 `zram_size_mb=256`、`zram_mem_limit_mb=128`。
- DTS 的 include 顺序是 `ipq6018.dtsi` → `ipq6018-ess.dtsi` →
  `ipq6018-512m.dtsi`；上游把 512m dtsi 改成只覆盖 `q6_region` 后，必须保留
  `ipq6018.dtsi` 在前，否则会缺节点/时钟定义。

## 实验性 backport（0006 / 0007 / 959）

- `patches/0006-qualcommax-qca-edma-port-tx-flow-lookup.patch` +
  `patches/0007-qualcommax-qca-edma-gso-members.patch`：来自 OpenWrt PR #27232
  （未合入）。0006 给命名端口出向帧独立 service code，修 IPv6 shaped flow
  双计数；0007 对 frag_list GSO 帧在 EDMA 里切 TSO，减少 Wi-Fi 上传 CPU。
- `files/package/kernel/mac80211/patches/ath11k/959-ath11k-ipq6018-ap-no-ul-ofdma.patch`：
  来自 2026-12-03 ath-next pending 邮件。关闭 IPQ6018 AP vdev 的上行
  OFDMA/MU-MIMO；2.4G/5G AP vdev 都受影响，DL OFDMA 保留。
- 两项都只有构建/产物级验证，未在 ZN-M2 实机 A/B；不要把它们当作
  已证实的性能/稳定性收益。

## 升级保留

`files/rootfs/etc/sysupgrade.conf` 会装进镜像，同时当前现网的 `/etc/sysupgrade.conf`
已经使用同一份清单。`sysupgrade` 默认清空 `rootfs_data`（overlay），所以清单里显式保留：

- 自定义 init/rc.d、`/etc/wxdet`、`/etc/xray`、`/etc/sing-box`、`/etc/cloudflared`、
  `/root`、`/usr/bin/{xray,ua3f,wxdet-gate}`、自定义 nft/LuCI 文件；
- **不保留** `/etc/svc/svc.sq`（15.8 MB，构建机上有一模一样的副本）。刷完后从
  构建机 `scp`/`cat` 回 `/etc/svc/svc.sq`，再 `/etc/init.d/cloudflared restart` 即可。
  这样升级备份约 18 MB，不会把 74 MB 的 `rootfs_data` 顶满。
- 现网升级前的整机备份仍按 `../Backup/` 的流程做一遍（含 svc.sq 与二进制）。
- `kmod-tcp-bbr` 改为 `=y` 随镜像进 rootfs：旧 overlay 的 6.18.55 `.ko` 在
  当前 6.18.x 内核上不能加载。

## 产物

固件在 `bin/targets/qualcommax/ipq60xx/`：

- `openwrt-qualcommax-ipq60xx-zn_m2-squashfs-factory.ubi`
- `openwrt-qualcommax-ipq60xx-zn_m2-squashfs-sysupgrade.bin`
- `openwrt-qualcommax-ipq60xx-zn_m2-initramfs-uImage.itb`
- `openwrt-qualcommax-ipq60xx-zn_m2.manifest`

packages 在 `bin/packages/aarch64_cortex-a53/`（feed 包）和
`bin/targets/qualcommax/ipq60xx/packages/`（kmods）。
