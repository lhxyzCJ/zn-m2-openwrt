# ZN-M2 OpenWrt

[![Build ZN-M2](https://github.com/lhxyzCJ/zn-m2-openwrt/actions/workflows/build.yml/badge.svg)](https://github.com/lhxyzCJ/zn-m2-openwrt/actions/workflows/build.yml)

## 简介

兆能 M2（Qualcomm IPQ6000 / IPQ6018）的 OpenWrt 构建仓库。本仓是官方
`openwrt/openwrt` 的补丁覆盖层，CI 手动触发后拉取 `upstream`（默认 `main`）
源码，应用 `patches/`、`files/`、`packages/`、`configs/`，编译固件与软件包。

## 编译

**GitHub Actions**：fork 本仓 → Actions → Run workflow（仅手动触发）。

- `mode=firmware`（默认）：编译完整固件，并用镜像 `.manifest` 校验
  `configs/zn_m2.config` 中选中的包。
- `mode=packages`：只编译配置选中的软件包（仍含 toolchain/内核依赖），不生成镜像；`upstream` 需与固件同源。
- `publish=false`：只上传 Artifact，不创建 Release；`prerelease=true`：创建 Pre-release。
- 产物上传至 Artifacts（14 天）；仅 `mode=firmware` 且 `publish=true` 时创建 Release
  （tag `zn-m2-<时间戳>`，`prerelease=true` 则标为 Pre-release），包含固件、
  `zn-m2-packages-*.tar.gz` 和 apk feed 索引 `*.adb`。

**本地编译**（仓库根目录）：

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

## 许可证

本仓原创部分（`.github/`、`.gitignore`、`apply.sh`、`configs/`、`README.md`、
`CHANGELOG.md`、`files/rootfs/`）采用 [MITNC-1.1](LICENSE)（MIT + No Capture
License）；上游衍生文件（`patches/`、`files/package/kernel/mac80211/patches/`、
`packages/rkp-ipid/`、`refs/` 等）保留原许可证，范围详见 [NOTICE](NOTICE)。
