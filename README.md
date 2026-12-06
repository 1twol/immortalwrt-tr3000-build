# Cudy TR3000 256MB ImmortalWrt 固件编译

本仓库只用于 **Cudy TR3000 v1 256MB**（设备标识 `cudy_tr3000-256mb-v1`）的固件编译，不适用于 128MB 版本。

## 编译入口

Actions 中按版本选择工作流：

| 工作流 | 源码 | 配置 |
| --- | --- | --- |
| `Build 25.12` | `chasey-dev/immortalwrt-mt798x-rebase@25.12` | `config/25.12-256m.config` |
| `Build 24.10` | `padavanonly/immortalwrt-mt798x-6.6@openwrt-24.10-6.6` | `config/256m.config` |
| `Build Auto` | 由 `Update Checker` 定时触发，默认同 25.12 | `config/25.12-256m.config` |
| `Build MentoHUST 25.12.2 APK` | 官方 ImmortalWrt 25.12.2 SDK + `sbwml/luci-app-mentohust` | 仅软件包 |

进入 `Build 25.12` 或 `Build 24.10` → `Run workflow`，仓库/分支/配置已预填，可按需修改。

| 输入 | 说明 | 默认 |
| --- | --- | --- |
| `commit` | 指定 commit，留空用分支最新 | 空 |
| `extras` | 是否编译第三方包（`extras/` 与 `package/`） | `true` |
| `ssh` | 是否开 SSH 进 `menuconfig` 并回推配置 | `false` |
| `release` | 是否发布到 Release | `true` |
| `prerelease` | 是否预发布 | `false` |

产物包含 `*sysupgrade.bin` 和 `sha256sums.txt`，同时上传 Artifacts 与 Release。

## 版本差异

- **25.12**：内核 6.12，包管理器 `apk`，带 MTK 闭源 WiFi 驱动
- **24.10**：内核 6.6，包管理器 `opkg`

25.12 刷完后安装软件用 `apk add`，24.10 用 `opkg install`。自编固件的 `kmod-*` 不要从在线源安装，内核版本不匹配会失败。

### 精简配置

`config/25.12-256m-slim.config` 按当前 TR3000 的实际用途维护，保留 MentoHUST、ZeroTier、UU 加速器、PushBot、TaskPlan、ttyd、UPnP、QoS、硬件加速、Wi-Fi 调度和流量统计。

精简版移除已停用的 aria2、FRP、Lucky、Bandix、Samba、Homebox，以及当前未使用的 USB 存储、蜂窝模块、WireGuard、PPPoE、IPsec、多余主题和诊断性装饰工具。以后需要恢复 USB、4G 或 VPN 支持时，应重新编译对应内核模块，不能直接在线安装。

### 缺失 kmod

25.12 的 `kmod-*` 必须与固件用同一份源码提交、同一份 `.config` 和同一套工具链构建。只在菜单里看到相同的内核版本号并不够，kernel ABI、vermagic 或依赖哈希不同都会导致无法安装或加载。

在 Actions 的 `Build 25.12` 里填写：

- `commit`：使用固件对应的源码提交；本次 2026-12-05 精简固件为 `458d2f7e9295ee3709dc4f0d5ca5fabbd4cc1863`
- `config`：`config/25.12-256m-slim.config`
- `extras`：`true`
- `extra_kmods`：空格分隔的包名，例如 `kmod-usb-storage kmod-usb-storage-extras`

第三方 kmod 需要先把源码放进 `package/`，或加入 `extras/clones.txt`，确保它在 menuconfig 中存在，再把最终包名填入 `extra_kmods`。

工作流会把额外 kmod 写进同一份 `.config`，执行 `make defconfig` 校验，再完整构建。由于新增 kmod 可能打开新的内核选项，最稳妥的做法是把这次生成的固件一起刷入，不能把它当成任意旧固件的补丁包。Release 和 Artifacts 中会包含：

- `source-commit.txt`：这次实际使用的源码提交
- `build-info.txt`：源码、配置和额外 kmod 清单
- `kmods.tar.gz`：与本次固件同源构建的全部 `kmod-*` 包及 `SHA256SUMS`

如果构建前后的内核配置没有变化，可以在同一构建对应的 25.12 设备上安装；更换源码提交或内核配置后必须重新构建并刷入：

```sh
mkdir -p /tmp/kmods
tar -xzf kmods.tar.gz -C /tmp/kmods
apk add --allow-untrusted /tmp/kmods/kmod-*.apk
```

24.10 使用 `.ipk`，安装命令为 `opkg install /tmp/kmods/kmod-*.ipk`。不要从官方 snapshot、其他编译机或仅版本号相同的固件里混装 kmod。

## 配置与第三方包

- `config/25.12-256m.config`、`config/256m.config`：对应版本的软件包选择
- `extras/clones.txt`：第三方包仓库列表，每行 `<url> [目标目录]`
- `extras/after-clone.sh` / `extras/after-feeds.sh`：克隆后、feeds 更新后的源码修正
- `package/`：随仓库携带的本地包，构建时复制进源码树
- `extras=false` 时跳过以上第三方内容，只编官方 feeds

当前第三方包：aurora 主题、bandix、taskplan、pushbot、mentohust、uugamebooster。

### 单独编译 MentoHUST APK

官方 25.12.2 源没有 MentoHUST。`Build MentoHUST 25.12.2 APK` 工作流使用官方
`mediatek/filogic` SDK，只生成以下 AArch64 软件包，不编译固件：

- `mentohust`
- `luci-app-mentohust`
- `luci-i18n-mentohust-zh-cn`

工作流会校验 SDK SHA-256、APK v3 文件头并生成 `SHA256SUMS`。默认发布到 Release；
也可以关闭 `release`，只从 Artifacts 下载。

## 刷写

刷写前备份当前配置：

```sh
ssh root@<router> 'sysupgrade -b /tmp/config.tar.gz'
scp root@<router>:/tmp/config.tar.gz ./backups/
```

上传固件后先在设备上校验：

```sh
scp <image>.bin root@<router>:/tmp/
ssh root@<router> 'sysupgrade -T /tmp/<image>.bin'
```

确认无误后再执行 `sysupgrade`，默认保留配置。

## U-Boot

`798x-UBOOT` 工作流编译 Cudy TR3000 的 DHCP U-Boot：

- 128M U-Boot：三分区布局，支持原厂 64MB、扩容 112MB、最大 122MB
- 256M U-Boot：单分区布局

## 定时更新

`Update Checker` 每月 1 日检查源码更新并触发 `Build Auto`。可在仓库 Settings → Variables 覆盖 `SOURCE_REPO`、`SOURCE_BRANCH`、`BUILD_CONFIG`、`BUILD_DEVICE`、`BUILD_EXTRAS`。

## License

[MIT](LICENSE) © P3TERX / 上游贡献者
