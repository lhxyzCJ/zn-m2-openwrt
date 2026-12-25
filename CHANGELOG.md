# ZN-M2 固件 Changelog

## 2026.12.26

### 变更

- 本仓原创部分迁移至 `MITNC-1.1`（MIT + No Capture License），同步更新
  `LICENSE`、`NOTICE` 与 `README.md`；上游 GPL-2.0 补丁及第三方代码保留
  原许可。

## 2026.12.21-0449

- Release：<https://github.com/lhxyzCJ/zn-m2-openwrt/releases/tag/zn-m2-2026.12.21-0449>
- 构建 commit：`2584ed7a415641b984cfb1f09e19a86976283b69`
- 上游：`openwrt/openwrt@56161168d7f28346aaa11e87ee225c27f3d1a9c2`
  （Linux 6.18.68，mac80211 backports 7.2-r22）
- 内核：`6.18.68~5f43da6c02129ae150d778d56f0db38d-r1`
- 系统镜像：`openwrt-qualcommax-ipq60xx-zn_m2-squashfs-sysupgrade.bin`
  - 17,008,886 bytes
  - SHA256 `237b6785aca73db8798cbd7f968c238470a91192c17dd2b90f65e9710adff63d`

### 变更

#### 跟随上游 6.18.68

- 上游基准从 `6.18.67` 更新到 `6.18.68`
  （`openwrt/openwrt@56161168d7f2`），补丁在新基准上验证可干净应用。
- mac80211 backports 仍为 `7.2-r22`；ath11k 不再依赖 `kmod-ath`，
  镜像/manifest 中无 `kmod-ath`。

#### 内存优化补丁

- **ath11k 980：RXDMA rings 使用私有 page_frag 缓存**
  - 来自 OpenWrt PR #27477（Mark Ruvald Pedersen / Sahil Bakshi）。
  - 每个 RXDMA ring 独立 `page_frag_cache`，隔离跨 ring/CE 的长生命周期
    32 KiB 页；空 skb 对齐由无效的 `skb_pull()` 改为 `skb_reserve()`。
  - PR 在 IPQ9574/QCN9074 444MB 上实测 `MemAvailable +67.8MB`。

- **ath11k 981：RXDMA monitor buffer 延迟分配**
  - 来自 OpenWrt PR #27480（Sahil Bakshi）。
  - `rxdma_mon_buf_ring` 的 4096 个 skb 不再在 pdev 初始化阶段预分配，
    改为 monitor 模式启动时按需分配，停止/重启复用，pdev teardown 释放。
  - PR 在 444MB 设备上空闲 `MemAvailable +36.8MB`；本仓已有 957 小环，
    实际空闲收益较小，但避免 monitor 未启用时的常驻占用。

- **mac80211 306：TXQ 内存上限按 RAM 缩放**
  - 来自 OpenWrt PR #25733（Hsiu-Chi Tsai）。
  - 每个 wiphy 的默认 `txq_memory_limit` 限制为
    `min(原默认, totalram / 32)`；ZN-M2 `MemTotal` 约 417MB，VHT radio
    默认上限由 16MiB 降到约 13MiB，降低有线到 Wi-Fi 泛洪时的峰值排队内存。

- **内核 psock ingress_skb 队列内存上限（patch 0010）**
  - `sk_psock_skb_redirect()` 排入目标 psock `ingress_skb` 的 skb 增加
    truesize 记账与上限，防止慢/卡死接收端把 skb 页无限固定在不可回收
    内核内存中。
  - 默认上限：单 psock `16 MiB`、全局 `64 MiB`；通过
    `net.core.sk_psock_ingress_max` 与
    `net.core.sk_psock_ingress_global_max`（字节，64 KiB–1 GiB）
    可在运行时调整，无需重编。
  - 超限时丢弃该 skb 并向两端报告 `ENOBUFS`，同时保留
    `SK_PSOCK_TX_ENABLED` 以便既有 backlog 继续排空。

#### CPU 频率解锁至 1.8 GHz

- 新增 `0011-qualcommax-ipq6018-m2-unlock-cpu-frequencies.patch`，
  将 ZN-M2 `cpu_opp_table` 的 1320/1440/1512/1608/1800 MHz 档位
  `supported-hw` mask 放开为 `0xf`，让 `qcom-cpufreq-nvmem`（IPQ6000
  versions=0x4）暴露完整 IPQ6018 OPP 表至 1.8 GHz。
- ZN-M2 使用固定 CPU SMPS、无电压调节；`/etc/rc.local` 的
  performance governor 会锁定到最高可用 OPP。
- 已实机验证：四核均运行在 `1800000 kHz`，可用档位
  `864000–1800000 kHz`，governor `performance`。

#### 构建、CI 与许可

- 新增 `0008`/`0009` 补丁，让 `tools/cmake` 与 toolchain gcc 使用
  `HOSTCC`/`HOSTCXX`，真正命中 ccache。
- CI 优化：构建改为仅手动触发（移除每周 schedule 与 push 自动构建）；
  磁盘清理改为可用空间低于 40 GiB 才执行；新增 host 工具/
  toolchain 缓存并按需恢复；ccache key 纳入 `patches/`、`files/`、
  `packages/`、`apply.sh`、`feeds.conf` 与上游 `Makefile`/workflow；
  `mode=packages` 改用 `make prepare`；补充 ccache 统计输出。
- 采用 `MITNC-1.0`（仅本仓原创部分），新增 `LICENSE`、
  `LICENSES/GPL-2.0.txt` 与 `NOTICE`；上游 GPL-2.0 补丁及第三方代码
  保留原许可。
- README 精简为项目简介与 GitHub Actions / 本地编译说明。

### 验证

- 构建 run `50730733293`：`main` @ `2584ed7`，`mode=firmware`、
  `publish=true`，成功（约 42m15s），生成正式 Release
  `zn-m2-2026.12.21-0449`（2026-12-21T05:30:44Z）。
- 镜像大小与 SHA256 已与 GitHub Release asset digest 核对一致。
- manifest 关键包：
  `kmod-mac80211` / `kmod-ath11k` `6.18.68.7.2-r22`、
  `ath11k-firmware-ipq6018 2024.10.14~15f05012-r2`、
  `wpad-basic-mbedtls 2026.12.03~96e58eab-r5`、
  `dnsmasq-full 2.93-r23`、`kmod-zram` / `kmod-tcp-bbr`
  `6.18.68-r1`、`kmod-rkp-ipid 6.18.68-r2`；`kmod-ath` 已不存在。
- 1.8 GHz 调频已在实机同内核固件（OpenWrt SNAPSHOT `r0-c63fe05`，
  Linux `6.18.68`）验证；本 Release 镜像本身未另行实机刷入。

### 已知限制

- `980`/`981`（ath11k）与 `306`（mac80211）均来自尚未合入的 OpenWrt PR，
  收益数据来自 PR 的 IPQ9574/QCN9074 444MB 平台，本仓未在 ZN-M2 上做
  A/B 实测；`981` 与 957 小环叠加后收益有限。
- `0010` psock 上限为 kernel 6.18 pending 补丁，默认值 16 MiB/64 MiB；
  如需针对具体负载调整，可在运行时写对应 sysctl。
- CPU 1.8 GHz 解锁未改电压（硬件固定 SMPS），只开放 OPP 档位；实际频率
  由 governor 决定，仓库不修改 `/etc/rc.local`。

## 2026.12.14-1137

- Release：<https://github.com/lhxyzCJ/zn-m2-openwrt/releases/tag/zn-m2-2026.12.14-1137>
- 构建 commit：`137a362cbd003a52fbf31a43bd201f1fa8a22124`
- 上游：`openwrt/openwrt@bce80a4b28e4d5cbf42b99433bf2d1563764ee4f`
  （Linux 6.18.67，mac80211 backports 7.2-r22）
- 内核：`6.18.67~5f43da6c02129ae150d778d56f0db38d-r1`
- 系统镜像：`openwrt-qualcommax-ipq60xx-zn_m2-squashfs-sysupgrade.bin`
  - 16,998,646 bytes
  - SHA256 `d48080fd6201b71c2a25a7730cce9327c64f0449def7061598ac5413b20eb279`

### 变更

#### 修正 957 低内存补丁（重要）

- 原 `957-ath11k-smallbuffers-zn-m2.patch` 的 hunk 头写 13 行、实际 21 行，
  `patch` 只应用了 TX completion ring 一段；1557 及更早版本实际只缩小了
  TX completion，RXDMA/monitor ring 仍是原值。
- 本版修正为 21 行，实际生效：TX completion 32768→2048、RXDMA buffer
  4096→1024、monitor status 1024→512、monitor buffer 4096→128、
  monitor destination 2048→128。
- 与 cron 构建 `2026.12.14-0836`（旧 957）对比，`ath11k.ko` 同尺寸不同 md5。

#### qca_edma：GSO 硬件切分 + 命名端口 flow 修复（实验）

- 来自 OpenWrt PR #27232（未合入）：
  - `bcd2565deb`：命名端口发出的帧使用独立 service code，跳过 PPE flow
    lookup，修 IPv6 shaped flow 双计数。
  - `233486a92a`：对 frag_list GSO 帧在 EDMA 里切 TSO，不再走
    `skb_gso_segment()` 重建 skb；AX3600 实测 Wi-Fi 上传 CPU
    17.6–24.4% → 14.6–16.4%。
- 只在同驱动/4 队列配置上编译通过，未在 IPQ6018 实机验证。

#### ath11k：IPQ6018 AP 关闭 UL OFDMA / UL MU-MIMO（实验）

- 来自 2026-12-03 ath-next pending 邮件（Christopher Griffin）。
- 只关 AP vdev 的上行 OFDMA/MU-MIMO，DL OFDMA 和 station vdev 不变；
  2.4G/5G AP vdev 都受 per-hw_params 影响。
- 原始证据是 2.7.0.1-02409 固件；本版仍用 stock 2.5.0.1-03982，收益未在
  本固件上证实。

#### 跟随上游 7.2-r22

- ath11k 不再依赖 `kmod-ath`，镜像少一个 `ath.ko`。
- mac80211：同信道 BSS 一起做 CAC、station link 跟随 AP 信道、CSA/TTLM 等修复。
- hostapd：CSA、20/160 MHz 中心频点、reload 撞 channel-switch、AP 跟随 station 宽度等修复。
- dnsmasq：随上游 r21 带入 12 个安全补丁（含 CVE-2026-133730、CVE-2026-149676、SAD DNS）。
- base-files：保留配置升级的 bridge 迁移修复。

### 验证

- 三个实验构建（base / +EDMA / +ath11k）全部成功，且 `publish=false`，
  只留 Artifact，没有产生 Release。
- 最终构建 run `49277418006` success。
- 镜像内 BDF md5 `535d125fb6a7a84174a13974f7f7323a`（stock `0x0555`），
  无 BDF VHT160 `0x1555`。
- 固件 `WLAN.HK.2.5.0.1-03982-QCAHKSWPL`（stock 2.5，未升级 2.7/2.12）。
- manifest：`kmod-mac80211 6.18.67.7.2-r22`、`kmod-ath` 已消失、
  `ath11k-firmware-ipq6018 2024.10.14~15f05012-r2`、`kmod-zram`、
  `kmod-tcp-bbr`、`kmod-rkp-ipid`。
- zram init/sysctl md5 与仓库一致，`sysupgrade.conf` 保留项存在。

### 已知限制

- 本版没有实机刷入验证；Wi-Fi、调频、zram、EDMA GSO、959 都只有构建/产物级验证。
- `0007` EDMA GSO 和 `959` UL OFDMA off 都是 upstream pending，未在
  IPQ6018/QCN5052 实机 A/B。
- 957 的 monitor ring 只有 128 项，monitor 抓包会大量丢帧。
- 2.7/2.12 固件没有采用：2.7 有 802.11s 崩溃/vdev 删除回归，2.12 非公开。
- 历史 cron Release `2026.12.14-0836` 已标 Pre-release；`2026.12.12-1557`
  同样受 957 hunk bug 影响，建议由本版替代。

## 2026.12.12-1557

> ⚠️ 本版 `957-ath11k-smallbuffers` 补丁的 hunk 头行数有误，`patch` 实际只应用了 TX completion ring 一段；RXDMA/monitor ring 仍是原值。
> 完整 ring 缩小见 `2026.12.14-1137`；本版建议由该版本替代。

- Release：<https://github.com/lhxyzCJ/zn-m2-openwrt/releases/tag/zn-m2-2026.12.12-1557>
- 构建 commit：`33b6d57df5c67fe652622babefc982c9956e0b0f`
- 上游：`openwrt/openwrt@cb4150534b63234f9ad5279158e2a991ae949100`
  （Linux 6.18.67，mac80211 backports 7.2-r21）
- 内核：`6.18.67~5f43da6c02129ae150d778d56f0db38d-r1`
- 系统镜像：`openwrt-qualcommax-ipq60xx-zn_m2-squashfs-sysupgrade.bin`
  - 16,988,406 bytes
  - SHA256 `c3a06c043e346c932b73ab2cf53b58133a4bccc4be20a5be610d4b3f6e6dfe0e`

### 变更

#### 结束 160MHz 实验

- 删除 `160mhz` 分支（本地和远端），不再合入/保留实验性 160MHz 改动。
- 本版 5GHz 使用 stock BDF：`opflags=0x0555`、checksum `0x4cd3`、
  md5 `535d125fb6a7a84174a13974f7f7323a`；不包含 BDF VHT160 `0x1555`。
- 不包含 958 实验驱动补丁，也不包含 ath11k 2.12 实验固件；5GHz 固件为
  stock `WLAN.HK.2.5.0.1-03982-QCAHKSWPL`。
- ZN-M2 的 QCN5052 硬件上限是每链 80MHz，真实连续 160MHz 不可用；该实验
  已作为负结果归档，不再发布日常镜像。

#### 跟随上游内核与驱动

- Linux 6.18.60 → **6.18.67**。
- IPQ6018 CPRv4/cpufreq：没有 MP5496 的板子（包括 ZN-M2）不再因为缺
  regulator 卡在 bootloader 频率，走“只调频、不调压”路径
  （本版只做构建验证，未实机复测调频）。
- `qca_edma`：上游改为 **512 项 RX ring + 2KB page fragment**
  （commit `4bc174377e52`），四个队列常驻 RX buffer 从约 32 MiB 降到约 4 MiB；
  同时带入上游多队列 RX/TX、NAPI/XPS、自适应中断合并等改动。
- mac80211 backports 7.2-r21：包含 OpenWrt 已回移的 ath11k 修复
  （WMI 越界、泄漏、MCS、重启后 station 计数等）以及 12 月合入的
  TTLM/MBSSID/channel-switch 等修复。

#### 补丁与固件优化

- 删除 `patches/0005-qualcommax-qca-edma-default-rx-ring-1024.patch`：
  该补丁在上游 512 ring + 2KB 分片后已打不上；按 512 重做也会把常驻
  RX 从 4 MiB 抬回 8 MiB。
- 保留 `957-ath11k-smallbuffers-zn-m2.patch`：降低 ath11k RXDMA、
  monitor、TX completion 等 ring 的常驻内存。
- 镜像内置 zram：
  - `/etc/init.d/zram`、`/etc/rc.d/S15zram`、`/etc/rc.d/K10zram`；
  - 默认按 `MemTotal` 1:1 建 zram（约 417 MiB），zstd 压缩；
  - `vm.swappiness=200`、`vm.page-cluster=0`（与现网配置一致）；
  - 可选 `zram_mem_limit_mb` 限制压缩后占用；保守配置可用
    `zram_size_mb=256`、`zram_mem_limit_mb=128`。
- `sysupgrade` 保留清单加入 `/etc/sysctl.d/99-zram.conf`，避免升级丢配置。

#### CI / 发布

- Release tag 使用 `target_commitish` 指向实际构建 commit；本版 tag
  `zn-m2-2026.12.12-1557` 指向 `33b6d57`，不再错误指向默认分支最新提交。
- 历史 160MHz 实验 Release `1040`、`1354` 已标记为 **Pre-release** 并加
  “已废弃、不要刷入”警告；资产未删除。

### 验证

- `apply.sh` 在 `cb41505` 上应用 0001–0004 全部成功；二次执行幂等。
- `feeds + make defconfig` 成功，`configs/zn_m2.config` 的 47 个
  `CONFIG_PACKAGE_*=y/m` 符号全部保留（missing=0）。
- GitHub Actions run `48994491785` success（1h39m21s）。
- 镜像内：
  - BDF `flags=0x0555`、checksum `0x4cd3`、md5 `535d...`、chainmask `0x3/0x3`；
  - q6_fw 版本 `WLAN.HK.2.5.0.1-03982-QCAHKSWPL`；
  - manifest：`kmod-mac80211 6.18.67.7.2-r21`、
    `ath11k-firmware-ipq6018 2024.10.14~15f05012-r2`、
    `kmod-zram`、`kmod-lib-zstd`、`kmod-tcp-bbr`、`kmod-rkp-ipid`；
  - zram init/sysctl 的 md5 与仓库一致，rc.d 链接和 sysupgrade 保留项均存在。

### 升级

1. 先备份现网配置与自定义 overlay。
2. 首次升级建议先刷 `initramfs-uImage.itb` 确认能启动，再刷
   `squashfs-sysupgrade.bin`。
3. 刷入后检查：
   - Wi-Fi 2.4G/5G 双 AP、`iw dev`、`dmesg`；
   - `/proc/swaps` 与 `/sys/block/zram0/mm_stat`；
   - `cpufreq` 的 `scaling_available_frequencies` / `scaling_cur_freq`。

### 已知限制

- 本版**未在实机刷入验证**；Wi-Fi、调频、zram、957 低内存 ring 的实机
  压测仍需完成。
- 上游 `main` 在本版构建后已继续前进；每周 cron 仍跟随 `main`，后续可能因
  设备列表/补丁上下文漂移导致构建失败。
- USB/调试包未裁剪，保留硬改 USB 与诊断能力。
- 160MHz 不可用是 QCN5052 射频硬件限制，不是本次固件可修复的软件开关。
