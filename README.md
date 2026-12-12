# Mango2 OpenWrt Builder

通过 GitHub Actions 构建 [OpenWrt PR #24886](https://github.com/openwrt/openwrt/pull/24886) 的固定源码，目标设备为 **GL.iNet GL-MG1300（Mango 2）**。

每次构建使用全新的源码目录，固定 OpenWrt、packages 和 LuCI 的提交，不复用旧编译目录或缓存。PR 源码树已包含 SPI-NOR 和 MG1300 设备支持两个提交，直接构建即可。

## 固件内容

以 PR 的设备默认配置为基础，仅额外选择以下软件包：

| 功能 | 软件包 |
| --- | --- |
| LuCI HTTPS 管理界面 | `luci-ssl` |
| 4G 模块内核驱动（QMI + AT 串口） | `kmod-usb-net-qmi-wwan`、`kmod-usb-serial-option` |
| ModemManager 及 LuCI 配置（含 `mmcli` 信号/短信管理） | `modemmanager`、`luci-proto-modemmanager` |
| USB 识别与驱动绑定诊断 | `usbutils` |
| WireGuard 及 LuCI 配置 | `kmod-wireguard`、`wireguard-tools`、`luci-proto-wireguard` |

USB 控制器、无线驱动等由 MG1300 profile 选择；USB 网络/串口底层驱动、ModemManager（`libqmi`/`libmbim`/`dbus`/`glib2`/`mmcli`）、WireGuard 的间接依赖由 `make defconfig` 解析。构建会核对配置片段中的选项是否实际生效。

IPv6、DHCP、DNS 和防火墙使用上游默认值。hostname 默认为 `Mango`；双频 Wi-Fi 的 SSID 默认为 `Mango`、国家为 `CN`，默认开启且不设密码（开放网络），信道和带宽沿用上游硬件检测结果。APN、蜂窝接口、WireGuard Peer 和路由在刷机后按实际网络配置。

`files/` 作为 OpenWrt 根文件系统 overlay 内置到镜像，并纳入构建输入 SHA256 和 build-info 归档；仅保留 MG1300 的 LAN IP / hostname / Wi-Fi 默认配置。采用官方 [Firmware Selector](https://firmware-selector.openwrt.org/?version=25.12.6) 的 `uci-defaults` 首次启动脚本方式，在上游生成配置后通过 `uci set` / `uci commit` 应用定制值，不覆盖整份 UCI 配置，也不修改 `config_generate`。参考该方式不改变本项目固定的 PR 源码版本。

`files/etc/uci-defaults/99-mango-defaults` 仅保留相对固定源码 `e507084c` 的定制值：

| 项目 | 上游默认 | 本项目 |
| --- | --- | --- |
| LAN IPv4 | `192.168.1.1/24` | `192.168.8.1/24`，使用 CIDR 格式，不另设 `netmask` |
| hostname | `OpenWrt` | `Mango` |
| Wi-Fi 国家 | 2.4/5 GHz 不指定国家 | `CN` |
| Wi-Fi SSID / 启用状态 | `OpenWrt`，默认禁用 | 两个无线接口均设为 `Mango`、`disabled=0` |

核对依据为固定版本的 [config_generate](https://github.com/openwrt/openwrt/blob/e507084c386fd415a31563a09def0dfa85191b2f/package/base-files/files/bin/config_generate) 和 [mac80211.uc](https://github.com/openwrt/openwrt/blob/e507084c386fd415a31563a09def0dfa85191b2f/package/network/config/wifi-scripts/files/lib/wifi/mac80211.uc)。2.4/5 GHz 加密默认即为 `none`，因此不重复设置。该版本在 `wifi-iface` 上设置 `disabled=1`，脚本只需将其改为 `0`，无需额外设置 `wifi-device.disabled`。LAN/WAN 端口由 MG1300 上游板级配置提供，LAN 静态协议、Wi-Fi 的 LAN 归属、AP 模式、信道和带宽等均沿用上游。

脚本仅通过 UCI 设置和提交上述定制值。无线检测与配置生成由上游 [boot](https://github.com/openwrt/openwrt/blob/e507084c386fd415a31563a09def0dfa85191b2f/package/base-files/files/etc/init.d/boot) 和 [无线 hotplug](https://github.com/openwrt/openwrt/blob/e507084c386fd415a31563a09def0dfa85191b2f/package/network/config/wifi-scripts/files/etc/hotplug.d/ieee80211/10-wifi-detect) 负责，默认设置脚本不再调用 `wifi config` 或维护独立日志。脚本成功退出后由系统从 `/etc/uci-defaults/` 删除，后续启动不再执行；只读原件仍保留在 `/rom/etc/uci-defaults/`。UCI 命令失败时返回非零，由系统保留脚本供下次启动执行。

源码仅应用三处最小补丁：

| 补丁 | 修改 |
| --- | --- |
| `patches/0002-base-files-board-json-tmpfs.patch` | 回移植上游 OpenWrt 提交 [`220bdab34e25`](https://github.com/openwrt/openwrt/commit/220bdab34e251a6478d924ad36d2a3dd7457cf50)：将静态板级数据持久化在 `/etc/board-base.json`（由 `preinit` 用 `[ -s ]` 校验，空文件可自愈），运行时 `/etc/board.json` 软链到 `/tmp/sysinfo/board.json`（tmpfs） |
| `patches/0003-wifi-scripts-board-json-tmpfs.patch` | 回移植上游 OpenWrt 提交 [`0a91f73d5336`](https://github.com/openwrt/openwrt/commit/0a91f73d5336a53ee60d743b92c3fcee74b36816)：`wifi-detect.uc` 从 `/etc/board-base.json` 读取基础数据，仅写入 tmpfs 中的 `/tmp/sysinfo/board.json`，避免每次开机重复写闪存及 UBIFS 异常断电导致 0 字节 `board.json` 令双频 Wi-Fi 无法启动 |
| `patches/0004-kernel-add-dji-ig832-usb-ids.patch` | 向 Linux 6.18 内核新增 `target/linux/generic/hack-6.18/781-usb-net-dji-ig832-modem-support.patch`：在 `option.c`（接口 0–3，`RSVD(4)`）与 `qmi_wwan.c`（接口 4，`QMI_QUIRK_SET_DTR`）中原生注册 DJI IG832（`2ca3:4006`），无需用户态 hotplug 脚本 |

补丁应用前执行 `git apply --check`，应用后检查脚本语法；不适用时停止构建。完整差异随构建信息保存。

## 配置入口

| 文件 | 用途 |
| --- | --- |
| `configs/release.json` | 固定源码 SHA、PR 编号、自有修订号与 Pre-release 标记 |
| `configs/mango2.config` | 设备和额外软件包选择 |
| `feeds.conf` | 固定官方 packages、LuCI 提交 |
| `patches/` | 构建时应用的源码补丁 |
| `files/` | 内置到固件根目录的文件（Mango 默认首次启动配置） |

当前源码：`e507084c386fd415a31563a09def0dfa85191b2f`。

当前版本：`OpenWrt-PR24886-e507084c-mango2-r10`。构建不会自动追踪 PR 更新。

## 构建与发布

| 触发方式 | 行为 |
| --- | --- |
| main push / Pull Request | 检查版本、发布逻辑和文件格式 |
| Actions → Build Mango2 → Run workflow，选择分支 | 完整构建并上传 Artifacts |
| 推送匹配配置的 `OpenWrt-PR*-mango2-r*` tag，或手动选择该 tag | 完整构建，成功后自动发布 Release |

发布版本时，先提交修改并确保检查通过，再创建配置对应的 tag：

```sh
release_tag=$(python3 scripts/release.py version)
git tag -a "$release_tag" -m "$release_tag"
git push origin "$release_tag"
```

修改配置、补丁、feeds 或构建发布实现时递增 `revision`；更新源码 SHA 时重新核对补丁与 feeds，并将 `revision` 设为 1。已发布的 tag 和附件不覆盖。

发布前会校验 MG1300 镜像、源码/feeds、构建输入、tag 与校验和。附件先上传到草稿，完整后再公开；当前设置为 **Pre-release，待实机验收**。

Release 和 `mango2-release-*` Artifact 包含：

- `*-sysupgrade.bin`：MG1300 固件。
- `*-build-output.tar.gz`：完整 `bin/`，包括原始镜像、匹配内核的软件包和清单。
- `*-build-info.tar.gz`：固定源码、feeds、展开配置、补丁差异和构建日志。
- `build-metadata.json`、`SHA256SUMS`：构建来源和产物校验信息。

`mango2-build-info-*` Artifact 单独保存诊断信息，失败时也会尝试上传。Artifacts 保留 14 天。工作流使用 Ubuntu 24.04，完整构建最长 6 小时，失败后尝试单线程输出详细日志。

## 使用

安装和升级均不保留配置，使用固件默认值重新生成配置，再按需设置。启动后通过 LAN 访问 `https://192.168.8.1`。

全新配置会生成 hostname `Mango` 和双频无密码 Wi-Fi `Mango`（国家 `CN`）；root 沿用上游默认无密码，不通过 workflow 注入密码。两个频段均不显式设置信道，信道和带宽由上游硬件检测生成。可在 LuCI 中设置密码。`files/etc/uci-defaults/99-mango-defaults` 只在首次启动时应用定制值，不包含旧配置迁移逻辑。

在 LuCI 中添加 **ModemManager** 接口、选择识别到的调制解调器设备路径（如 `/sys/devices/platform/1e1c0000.xhci/usb1/1-1`）、填写 APN 和 `IP type`（如 `ipv4v6`），并将 **Initial EPS Bearer** 设为 **`default`**（否则 LTE 初始附着承载默认仅 `ipv4`，可能导致双栈拨号 IPv6 报 `ip-version-mismatch`），再加入 `wan` 防火墙区域。WireGuard 的密钥、Peer、路由和防火墙按用途配置；经 4G IPv6 回连时建议将 WireGuard 接口 **MTU** 设为 **`1280`**，避免超出 4G 链路 MTU（如电信 `1432`）触发大包黑洞。可用 `lsusb`、`lsusb -t` 检查驱动绑定。

### DJI 模块原生驱动与 ModemManager 管理

`patches/0004-kernel-add-dji-ig832-usb-ids.patch` 在 Linux 6.18.44 内核中直接注册 DJI IG832（`2ca3:4006`）：接口 0–3 绑定 `option`，接口 4 以 `QMI_QUIRK_SET_DTR` 绑定 `qmi_wwan`。模块保持原厂 QMI 模式，不修改模块 NVRAM，无双层 NAT，原生支持 IPv4/IPv6 双栈。

更换内核大版本（如离开 `6.18`）时需同步调整内核补丁目录名与上下文。内置后的新固件仍需验收冷启动、热插拔和 ModemManager 断线重连。

### 信号诊断与短信（`mmcli`）

ModemManager 接管模块后，统一通过 `mmcli` 查看状态、信号和短信（不再直接操作裸串口）：

```sh
mmcli -L
mmcli -m 0
mmcli -m 0 --signal-get
mmcli -m 0 --messaging-list-sms
```

这是 PR 测试固件。刷写方式见 [PR 安装说明](https://github.com/openwrt/openwrt/pull/24886)；从 GL 原厂迁移时不保留配置，刷写前备份并确认恢复方法。**仅用于 MG1300，不能刷入 MT1300。** 编译通过后仍需实机验证网络、无线、USB 和升级功能。

本地检查构建发布代码：

```sh
python3 -m unittest discover -s tests -v
python3 scripts/release.py version
sh -n files/etc/uci-defaults/99-mango-defaults
git diff --check
```
