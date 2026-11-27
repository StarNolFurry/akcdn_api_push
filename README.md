# Akile CDN 入口白名单自动同步

自动把本机当前的公网 IPv4 同步到 [Akile CDN](https://akile.ai) 控制台的**规则入口白名单**，适用于家宽动态 IP、路由器拨号、软路由等场景。

单文件静态编译，无任何运行时依赖，可直接跑在 **OpenWrt 路由器、Linux 服务器 / 树莓派、Windows** 上。

---

## 特性

- **动态 IP 自动跟随**：轮询公网 IP，发生变化后立即调用 Open API 更新白名单，无需人工干预
- **多 IP 探测源**：依次尝试 ipip.net → 3322.org → taobao.com → ipify.org，任一可用即可（优先国内链路）
- **失败微信通知**：提交失败时通过 ServerChan 推送告警，同一 IP 只提醒一次，成功后自动重置
- **超轻量**：纯 Go 静态二进制，CGO 关闭，典型内存占用 < 10 MB，适配路由器 128 MB 内存环境
- **OpenWrt 原生集成**：procd init 脚本 + 开机自启 + 崩溃自动重启，一键安装
- **11 种 CPU 架构**：mips / mipsle / mips64 / mips64le / armv7 / arm64 / riscv64 / x86_64 / amd64 / Windows amd64 / Windows arm64

---

## 工作流程

```mermaid
flowchart LR
    A["启动服务"] --> B["读取配置 config.json"]
    B --> C["轮询公网 IP<br/>间隔可配，默认 60s"]
    C --> D{"IP 与已生效白名单一致?"}
    D -- 是 --> C
    D -- 否 --> E["PUT /rules/{id}/entry-whitelist"]
    E --> F{"提交成功?"}
    F -- 成功 --> G["记录已生效 IP<br/>重置通知状态"] --> C
    F -- 失败 --> H["ServerChan 微信告警<br/>同一 IP 仅一次"] --> C
```

调用的接口（Akile CDN Open API）：

| 用途 | 方法与路径 |
|---|---|
| 拉取规则列表（初始化时校验 Key） | `GET /rules` |
| 更新入口白名单 | `PUT /rules/{rule_id}/entry-whitelist`，Body：`{"entry_whitelist": "<IP>"}` |

鉴权使用请求头 `X-API-Key`，客户端侧限制 **120 请求/分钟**。

---

## 快速安装

### OpenWrt / iStoreOS / LEDE（一键）

```bash
wget -O - https://raw.githubusercontent.com/StarNolFurry/akcdn_api_push/main/bootstrap-openwrt.sh | sh
```

curl 同理：

```bash
curl -fsSL https://raw.githubusercontent.com/StarNolFurry/akcdn_api_push/main/bootstrap-openwrt.sh | sh
```

执行后脚本会自动完成：识别固件与机型 → 匹配 CPU 架构 → 下载对应二进制 → 安装到 `/usr/sbin/akile-whitelist` → 写入 `/etc/init.d/akile-whitelist` → 交互式输入 API Key / 规则 ID / 轮询间隔 → 设置开机自启并启动。

**已内置机型识别**：

| 机型 | 平台 | 架构 |
|---|---|---|
| **JDCloud RE-SS-01** | `qualcommax/ipq60xx`（IPQ6000, Cortex-A53） | arm64 |
| JDCloud RE-CS-02 | `qualcommax/ipq60xx` | arm64 |
| 小米 CR660x / Redmi AX6S | `mediatek/mt7981` | arm64 |
| 极路由 / 小米 R3G / AC2100 | `ramips/mt7621` | mipsle |
| 老款 MT7620 路由 | `ramips/mt7620` | mipsle |
| x86 软路由（ESXi / iKuai） | `x86/64` | amd64 |

未识别机型也可正常安装——脚本会退回按 `uname -m` 自动匹配架构，仅少一行机型提示。

### Linux 桌面 / 服务器

```bash
curl -fsSL https://raw.githubusercontent.com/StarNolFurry/akcdn_api_push/main/bootstrap-linux.sh | sudo bash
```

安装到 `/usr/local/bin/akile-whitelist`，随后进入交互式初始化。

### Windows

1. 到 [Releases](https://github.com/StarNolFurry/akcdn_api_push/releases/latest) 下载 `akile-whitelist-windows-amd64.exe`（ARM 设备选 `arm64`）
2. 命令行运行一次初始化：

```powershell
.\akile-whitelist-windows-amd64.exe --setup
```

3. 之后直接双击或运行即可，配置保存在 `%APPDATA%\akile-whitelist\config.json`

### 离线安装（无外网 / GitHub 不通）

在能上网的机器下载两个文件，然后 scp 到目标机器：

```bash
# 电脑上
scp dist/install-openwrt.sh dist/akile-whitelist-openwrt-arm64 root@192.168.1.1:/tmp/

# 路由器上
chmod +x /tmp/install-openwrt.sh /tmp/akile-whitelist-openwrt-arm64
sh /tmp/install-openwrt.sh /tmp/akile-whitelist-openwrt-arm64
```

脚本支持三种来源优先级：**命令行参数 → 脚本同目录 → GitHub Release 自动下载**。

---

## 配置

### 首次初始化

任何平台都可以通过 `--setup` 重新配置（已存在的配置会作为默认值，直接回车即保留）：

```bash
akile-whitelist --setup
```

初始化流程：输入 API Key → 自动拉取规则列表 → 选择/输入规则 ID → 设置轮询间隔 → 输入 ServerChan SendKey → 写入配置文件。

### 配置文件

```json
{
  "api_key": "ak_xxxxxxxxxxxxxxxx",
  "rule_id": "12345",
  "api_base": "https://cdnapi.akile.ai/api/open",
  "poll_interval_seconds": 60,
  "serverchan_key": "SCTxxxxxxxxxxxx"
}
```

| 字段 | 必填 | 说明 |
|---|---|---|
| `api_key` | 是 | Akile 控制台生成的 API Key |
| `rule_id` | 是 | 要更新入口白名单的规则 ID |
| `api_base` | 否 | 接口地址，默认 `https://cdnapi.akile.ai/api/open` |
| `poll_interval_seconds` | 否 | 轮询间隔，默认 `60`，最小值 `5` |
| `serverchan_key` | 是 | ServerChan SendKey，支持 `SCT`（Turbo）与 `sctp`（Server酱³） |

> 当前版本初始化时要求必须填写 ServerChan Key（用于提交失败告警）。

**配置路径查找顺序**：

1. 环境变量 `AKILE_CONFIG_PATH` 指定的路径
2. Linux root 用户：`/etc/akile-whitelist/config.json`
3. 其他情况：用户配置目录（Windows `%APPDATA%\akile-whitelist\config.json`，Linux `~/.config/akile-whitelist/config.json`）

配置文件以 `0600` 权限写入，API Key 为明文存储，请勿随意分享该文件。

---

## 运维

### OpenWrt

```bash
/etc/init.d/akile-whitelist status     # 查看状态
/etc/init.d/akile-whitelist restart    # 重启
/etc/init.d/akile-whitelist stop       # 停止
logread -f | grep akile                # 实时日志
akile-whitelist --setup                # 重新配置
```

服务由 procd 托管：进程异常退出 5 秒后自动重启，随系统开机自启。

**卸载**：

```bash
/etc/init.d/akile-whitelist disable
rm -f /usr/sbin/akile-whitelist /etc/init.d/akile-whitelist
rm -rf /etc/akile-whitelist
```

### Linux

`install.sh` 只负责安装二进制并初始化，不注册服务。需要开机自启可自行添加 systemd 单元（可选）：

```ini
# /etc/systemd/system/akile-whitelist.service
[Unit]
Description=Akile CDN entry whitelist sync
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/usr/local/bin/akile-whitelist
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload && systemctl enable --now akile-whitelist
journalctl -u akile-whitelist -f
```

---

## 从源码构建

需要 Go 1.21+。

一键交叉编译全部平台（产物输出到 `dist/`，并附带安装脚本）：

```powershell
powershell -ExecutionPolicy Bypass -File .\build.ps1
```

或手动编译单个目标：

```bash
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -trimpath -ldflags '-s -w' -o akile-whitelist-openwrt-arm64 .
```

### Release 资产清单

发布时需要把 `dist/` 下的文件全部上传到 GitHub Release：

| 文件 | 用途 |
|---|---|
| `akile-whitelist-openwrt-{mips,mipsle,mips64,mips64le,armv7,arm64,riscv64,x86_64}` | OpenWrt 各架构 |
| `akile-whitelist-linux-{amd64,arm64}` | Linux 桌面 / 服务器 |
| `akile-whitelist-windows-{amd64,arm64}.exe` | Windows |
| `install-openwrt.sh` | OpenWrt 完整安装脚本 |
| `install.sh` | Linux 完整安装脚本 |
| `init.d.akile-whitelist` | procd 服务脚本 |
| `bootstrap-openwrt.sh` / `bootstrap-linux.sh` | 引导脚本（仓库根目录也需保留一份） |

脚本中所有下载链接统一使用 `https://github.com/StarNolFurry/akcdn_api_push/releases/latest/download/<文件名>`，发布新版本时无需改动脚本。

---

## 常见问题

**Q：下载时报 404 / 下载失败**

`releases/latest/download/` 只会重定向到**最新且非 Pre-release** 的 Release，且文件名必须完全一致。请检查该 Release 是否为 Latest、资产是否已上传。脚本在下载失败时会打印手动安装指引。

**Q：提示"收到的不是有效的 ELF 可执行文件"**

说明下载到的是 404 HTML 页面而非二进制。脚本通过 ELF magic（`7f 45 4c 46`）校验，兼容 `od` / `hexdump` / `xxd` 缺失的精简 BusyBox 固件。

**Q：路由器架构怎么确认**

```bash
uname -m            # aarch64 / mipsel / x86_64 ...
cat /etc/openwrt_release | grep TARGET
```

**Q：服务启动失败**

多半是网络未就绪或配置缺失：

```bash
logread | grep akile
ls -l /etc/akile-whitelist/config.json
```

procd 会在网络可用后自动拉起；也可手动 `/etc/init.d/akile-whitelist restart`。

**Q：如何验证白名单真的更新了**

```bash
logread -f | grep akile
# 应看到：白名单提交成功: 规则 xxx -> 1.2.3.4
```

也可登录 Akile 控制台查看对应规则的入口白名单。

**Q：不想每次 IP 变化都提交**

当前逻辑为 IP 变化即提交（幂等 PUT），客户端限速 120 请求/分钟，正常家庭宽带完全不会触发限流。若担心频率，可把 `poll_interval_seconds` 调大。

---

## 目录结构

```
.
├── main.go                    程序入口与 --setup 参数处理
├── config.go                  配置读写与路径解析
├── setup.go                   交互式初始化
├── api.go                     Akile Open API 客户端（含令牌桶限流）
├── poll.go                    IP 轮询与白名单提交主循环
├── ip.go                      公网 IP 探测（多源 fallback）
├── serverchan.go              ServerChan 通知
├── build.ps1                  交叉编译脚本
├── install.sh                 Linux 安装脚本
├── bootstrap-linux.sh         Linux 一键引导脚本
├── bootstrap-openwrt.sh       OpenWrt 一键引导脚本
├── openwrt/
│   ├── install-openwrt.sh     OpenWrt 完整安装脚本
│   └── init.d.akile-whitelist procd 服务脚本
└── dist/                      构建产物（不入库）
```
