# ZN-M2 固件 Changelog

## 2026.12.12-1557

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
