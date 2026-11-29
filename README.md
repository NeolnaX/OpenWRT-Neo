# OpenWRT-Neo

基于 GitHub Actions 的 ImmortalWrt 云编译固件仓库，集成 `ua2f-rs`（Rust + Aya eBPF TC + Connmark 门控 Flowtable 分流）及常用网络/系统组件。

## 支持平台

- **X86** (`x86_64`)
- **ROCKCHIP** (`armv8` — NanoPi R4S/R5S/R6S 等)
- **MEDIATEK Filogic** (`MT7981` / `MT7986` / `MT7988`，含 Wi-Fi / 无 Wi-Fi)
- **QUALCOMMAX** (`IPQ60XX` / `IPQ807X`，含 Wi-Fi / 无 Wi-Fi)
- **QUALCOMMBE** (`IPQ53XX` / `IPQ95XX`)
- **AIROHA** (`AN7581` / `AN7583`)

## 核心预装功能

- **UA2F-RS (`luci-app-ua2f-rs`)**：支持 eBPF TC 快速路径与 `fw4` Connmark 门控硬件/软件流表卸载
- **网络与管理**：`HomeProxy`、`FullCone NAT`、`UPnP`、`WolUltra`、`AutoReboot`、`vantage` 主题
- **排错工具**：`curl`、`iperf3`、`conntrack`、`tc-tiny`、`btop`

## 默认登录信息

- **后台地址**：`http://192.168.10.1`
- **用户名**：`root`（默认空密码，除非在工作流 `WRT_PW` 中显式设置）
- **默认 Wi-Fi**：`OWRT` / 密码 `12345678`

## 自动编译与手动工作流

- **定时编译**：每天北京时间 `05:00` 自动执行 `Auto-Clean` 后触发全平台编译
- **手动清理**：`Auto-Clean` 支持勾选 `purge_all` 彻底清空历史 Release 与工作流记录
- **配置预检**：`WRT-TEST` 可仅生成 `.config` 而不执行完整编译
