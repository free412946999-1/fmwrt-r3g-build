# fmwrt-r3g-build

通过 GitHub Actions 为 **小米路由器 3G（Mi Router 3G / R3G，MT7621A + MT7603E + MT7612E，128MB NAND / 256MB 内存，`ramips/mt7621`）** 从 **FanchmWrt** 源码自动编译固件。插件与功能参考 **G100S-17N3（100S）** 的 FanchmWrt 固件。

- 上游源码：`https://github.com/fanchmwrt/fanchmwrt` 分支 `fanchmwrt-25.12.6`
- 工作流：`.github/workflows/build-r3g.yml`
- 设备配置：`config/r3g.config`（`CONFIG_TARGET_ramips_mt7621_DEVICE_xiaomi_mi-router-3g=y`，IMAGE_SIZE 124416k）
- feeds：`config/feeds-r3g.conf`
  - `immortalwrt/packages`、`immortalwrt/luci`（分支 `openwrt-25.12`，与 100S 固件同源的软件包，提供 zerotier / cpufreq / ua2f / vlmcsd 等插件）
  - `openwrt/routing`、`openwrt/telephony`、`openwrt/video`（分支 `openwrt-25.12`）
  - `fanchmwrt/fanchmwrt-packages`（fwx 全套 + fanchmwrt 主题）
- 随固件编入的本地包：`package/luci-app-opassistant-relay/`（OPAssistant 云中转插件 1.0.0-r1，源码来自 OPAssistant-relay-release `src/router-plugin`）

## 包含的插件（参考 100S）

| 类别 | 包 |
|---|---|
| 主题/桌面 | luci-theme-fanchmwrt、fwx 全套（dashboard / topology / appfilter / macfilter / qos / record / session-stat / traffic-stat / user / wireless / feature…由 FanchmWrt 默认带出） |
| 外网中转 | **luci-app-opassistant-relay**（OPAssistant 云端中继，配好 device_key/access_key 即可外网管理） |
| 异地组网 | luci-app-zerotier + zerotier |
| 文件/共享 | luci-app-filebrowser、luci-app-ksmbd、luci-app-samba4 |
| 网络工具 | luci-app-upnp、luci-app-wol、luci-app-openvpn、luci-proto-wireguard、luci-app-smartdns、luci-app-ua2f |
| 系统工具 | luci-app-cpufreq、luci-app-advanced-reboot、luci-app-uhttpd、luci-app-vlmcsd、luci-app-package-manager |
| 中文语言 | 以上各应用的 `luci-i18n-*-zh-cn` |

> 100S 上的 `luci-app-zte-pon / zte-iptv / zte-sqm / npu-qos / qosd` 等为中兴 ZTE 光猫路由硬件专属，R3G（MT7621）不适用，未包含。

## 触发方式

1. 推送 `config/**`、`package/**` 或工作流文件到 `main` 分支 — 自动触发（本仓库首次推送即触发）。
2. Actions 页面选择 `Build Xiaomi R3G FanchmWrt` → `Run workflow` 手动触发。

## 构建流程

1. 清理 runner 磁盘；安装 OpenWrt 编译依赖
2. 克隆 `fanchmwrt/fanchmwrt`（`fanchmwrt-25.12.6`），写入 feeds 配置，拷入 `package/luci-app-opassistant-relay`
3. `./scripts/feeds update -a && ./scripts/feeds install -a`
4. 写入 `.config` 种子并 `make defconfig`，打印关键配置校验
5. `make download` 下载源码 tarball
6. `make -j$(nproc)` 编译固件
7. 收集 `bin/targets/ramips/mt7621/*xiaomi_mi-router-3g*`、`sha256sums`、`.manifest`、插件 apk、`build.log`、解析后的 `.config` 到 `dist/`
8. 上传 artifact（30 天）并发布/更新 GitHub Release（tag `r3g-25.12.6`）

## 产物

Release 页面：`https://github.com/free412946999-1/fmwrt-r3g-build/releases`

- `openwrt-ramips-mt7621-xiaomi_mi-router-3g-squashfs-sysupgrade.bin`（系统内升级用）
- `openwrt-ramips-mt7621-xiaomi_mi-router-3g-initramfs-kernel.bin`（过渡/救砖用）
- `openwrt-ramips-mt7621-xiaomi_mi-router-3g.manifest`
- `sha256sums`
- `luci-app-opassistant-relay-*.apk`（单独插件包，可给已装 FanchmWrt 的 R3G 补装）

## 刷写提示（风险自负）

- **已在 OpenWrt / FanchmWrt 系统内**：LuCI → 系统 → 备份/升级 → 刷写 sysupgrade 镜像（跨版本不要勾选保留配置）；或 SSH：`sysupgrade -n /tmp/xxx-squashfs-sysupgrade.bin`
- **原厂固件**：先开启 SSH（开发版固件/漏洞脚本），再 `mtd` 写入；或先刷 breed 后在 Breed Web 恢复控制台刷写
- **仅适用于 R3G 一代（NAND 128MB，`xiaomi_mi-router-3g`）**；R3G v2 是 16MB NOR（`xiaomi_mi-router-3g-v2`），固件不通用
- 首次启动默认管理地址 `192.168.1.1`，root 无密码
