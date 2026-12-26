# U30 SIP Stack

### SIP 与蜂窝语音互通参考架构

基于 **OpenWrt · Asterisk · gsm2sip · Tailscale**，将 SIP 终端接入 U30 Pro 蜂窝语音链路，覆盖分机注册、呼叫路由、音频桥接、跨网段转发与链路诊断。

本仓库汇集特定硬件环境下的配置快照、OpenWrt 服务脚本与实测记录，供具备 Linux、SIP 和网络运维基础的使用者复现与研究。

> **本项目仅供学习、技术研究和测试使用。** 请在本人所有或已获明确授权的设备、网络和号码上进行实验，并遵守适用法律法规及运营商服务协议。禁止用于违法违规活动。

## 项目概览

| 层级 | 组件 | 职责 |
| --- | --- | --- |
| 终端接入 | Linphone / MicroSIP | SIP 注册、呼叫发起与媒体收发 |
| 呼叫控制 | Asterisk / PJSIP | 分机认证、拨号计划、入站分发与媒体锚定 |
| 蜂窝桥接 | gsm2sipd | 对接 SIP、ALSA 音频与模组 AT 呼叫控制 |
| 网络互联 | OpenWrt / Tailscale / firewall4 | 跨网段接入、NAT 转发与 MTU 适配 |
| 服务管理 | procd | 进程托管、启动条件与异常重启 |

配置包含 SIP 出局至蜂窝网络、蜂窝入站至分机组，以及 Asterisk `600` 回声测试入口。分机 `1001`、`1003` 面向客户端，分机 `1002` 用于蜂窝网关。

## 系统架构

```mermaid
flowchart TD
    home[家庭网络 SIP 终端] -->|UDP 5060| relay[SIP 中继主机]
    relay -->|Tailscale / UDP 5070| pbx[Asterisk / PJSIP]
    local[U30 热点 SIP 终端] -->|UDP 5060| pbx
    pbx <-->|本机 SIP / RTP| gateway[gsm2sipd]
    gateway <-->|ALSA 音频 / AT 控制| modem[蜂窝模组]
    modem <--> mobile[运营商语音网络]
```

参考部署将 Asterisk 与 gsm2sipd 运行在 U30 网关本机。家庭网络经 SIP 中继主机进入 `transport-home`，热点客户端直接访问网关。Asterisk 容器名为 `sip-asterisk`，配置挂载目录为 `/srv/sip/asterisk/etc/asterisk`，gsm2sipd 使用分机 `1002` 注册至 `127.0.0.1:5060`，本地 SIP 端口为 `5062`。

历史记录还包含公网蜂窝接入实验及其停用过程。该入口的复现需单独核对 DNS、端口映射、访问控制与媒体回程。链路演变和验证结果见迁移记录。[阅读迁移记录](docs/u30pro-sip-migration.md)

## 仓库结构

```text
.
├── asterisk/       PJSIP、拨号计划、HTTP、日志与模块配置
├── gsm2sip/        蜂窝网关与 ALSA 音频配置
├── init.d/         OpenWrt procd 服务脚本
├── network/        firewall4、nftables 与回滚参考
└── docs/           迁移、编解码与 MTU 验证记录
```

| 文件 | 用途 |
| --- | --- |
| `asterisk/pjsip.conf` | 传输、分机认证、AOR、NAT 与媒体地址 |
| `asterisk/extensions.conf` | 分机互拨、蜂窝出入局、回声测试与录音 |
| `gsm2sip/gateway.conf` | SIP 注册、网关标识与音频设备映射 |
| `gsm2sip/alsa.conf` | ALSA 设备与音频配置 |
| `init.d/gsm2sip-u30` | `/srv/sip/` 布局下的网关服务 |
| `init.d/u30-sip`、`init.d/u30-sip-gateway` | `/etc/u30-sip/` 布局下的原生服务参考 |
| `network/n200-firewall.conf` | SIP 中继主机的防火墙配置快照 |
| `network/n200-nft-10-gpt-sip-mtu.nft` | 家庭 SIP 链路的 MTU 适配规则 |
| `network/n200-nft-91-gpt-sip-mtu.nft.disabled` | 已停用的重复规则存档 |
| `network/n200-ROLLBACK.txt` | 历史变更的回滚命令参考 |
| `network/u30-firewall.conf` | U30 网关的防火墙配置快照 |

## 部署准备

### 环境与依赖

- 支持模组语音及相应 ALSA 音频设备的 U30 Pro / OpenWrt 环境，以及具备语音能力的 SIM 卡。
- 可用的 Asterisk / PJSIP 运行环境，以及与目标架构和系统 ABI 匹配的 gsm2sipd。
- SIP 客户端，以及与所选拓扑匹配的路由、DNS 和 Tailscale 连通性。
- 对目标环境有效的备份、服务路径、音频设备编号及凭据。

参考容器环境使用 Asterisk 20.6 ARM64。网关二进制通过 `v1.0.0` Release 提供，使用时需核对目标环境兼容性。Asterisk 容器镜像和独立 call-panel 应用需另行准备。[查看网关发布附件](https://github.com/halyfuAWA/u30-sip-stack/releases/tag/v1.0.0)

U30 Pro 的 Linux `6.12.94-u30pro-p1` Clang 18 音频构建提供内核 Image、64 MiB boot 镜像、326 个配套模块、内核配置及 SHA-256 校验文件。历史实机验证覆盖启动、音频声卡、Wi-Fi 与 CPU 调频，适用环境及版本要求见发布说明。[查看音频内核发布](https://github.com/halyfuAWA/u30-sip-stack/releases/tag/kernel-6.12.94-u30pro-p1-clang18-audio-20261215)

### 环境参数

配置与文档中的环境标识采用 `${NAME}` 形式的占位符。请在部署副本中逐项替换并检查最终文件。

| 占位符 | 含义 |
| --- | --- |
| `${SIP_DOMAIN}` | 客户端使用的 SIP 域名 |
| `${GATEWAY_HOTSPOT_IP}` | U30 热点侧网关地址 |
| `${GATEWAY_TAILSCALE_IP}` | U30 的 Tailscale 地址 |
| `${SIP_RELAY_LAN_IP}` | SIP 中继主机的局域网地址 |
| `${PHONE_LAN_IP}` | 抓包与链路诊断使用的客户端地址 |
| `${PUBLIC_IP}` | 公网实验入口使用的外部地址 |
| `${SIP_PASSWORD_1001}`、`${SIP_PASSWORD_1002}`、`${SIP_PASSWORD_1003}` | 各分机的独立认证密码 |
| `${PSTN_NUMBER}` | 测试呼叫使用的授权目标号码 |

`extensions.conf` 中的 `${EXTEN}`、`${GSM_DEST}`、`${ARG1}` 和 `${UNIQUEID}` 属于 Asterisk 运行时变量，应保留其表达式。地址类占位符之外，文件中的网段、SNAT 地址、接口名和设备编号也需按实际环境核对。

### 配置适配顺序

1. 确定 Asterisk 的运行方式和配置目录，选择匹配的 procd 脚本与服务路径。
2. 配置 PJSIP 传输、分机密码和媒体地址，保持 `1002` 的服务端与网关端凭据一致。
3. 核对 `gateway.conf` 的 SIP 服务器、网关标识、ALSA 设备及采样参数。
4. 按实际拓扑适配路由、NAT 和 MTU 规则，审阅防火墙快照中的每一项开放策略。
5. 准备拨号计划引用的 `gpt-panel-dialplan.conf` 和 PJSIP 引用的 `gpt-panel-pjsip.conf`，或按部署需求调整对应 `#include`。
6. 先验证分机注册与 `600` 回声，再验证蜂窝出入局、双向音频和挂断后的资源释放。

## 验证与诊断

| 检查层级 | 观察项 |
| --- | --- |
| SIP 传输 | 实际 SIP 请求与响应、监听地址、入口端口 |
| 分机注册 | 认证结果、Contact 地址、可达性与传输选择 |
| 呼叫控制 | INVITE 响应、拨号计划命中、接通与挂断流程 |
| 媒体链路 | SDP 地址、RTP 双向计数、编解码协商与人工试听 |
| 蜂窝状态 | 模组呼叫状态、音频收发、挂断后通道释放 |

以下命令适用于参考容器布局，执行前请核对容器名。

```sh
docker exec sip-asterisk asterisk -rx 'core show uptime'
docker exec sip-asterisk asterisk -rx 'pjsip show contacts'
docker exec sip-asterisk asterisk -rx 'pjsip show transport transport-home'
docker exec sip-asterisk asterisk -rx 'core show channels'
```

### 已记录的工程注意事项

- **家庭入口的传输选择**。`transport-home` 使用 `symmetric_transport=yes`，以保持动态 Contact 的请求回程与注册入口一致。修改 transport 后，应在空闲窗口重启 Asterisk，并检查客户端重新注册后的 Contact。
- **网关号码与环路检测**。`own_number` 与测试目标号码重合时，历史实验出现过 `488 Not Acceptable Here`。网关标识应结合自身路由设计设置。
- **UDP 链路探测**。当前 SIP 示例采用 UDP，可通过 SIP 请求及响应检查可达性。
- **服务实例定位**。维护前核对实际进程、挂载目录和 SIP 监听端口，确保读取与修改的是目标实例的配置。
- **MTU 规则的加载位置**。`n200-nft-10-gpt-sip-mtu.nft` 保留了针对特定家庭路径的 IPv4 分片标记处理，适配时需核对接口、网段、计数器及 firewall4 加载上下文。

具体测试条件、结果与尚待验证的项目保留在对应文档中。

## 技术文档

- Asterisk 本机迁移、多入口接入、Contact 传输选择与通话排查。[迁移与接入记录](docs/u30pro-sip-migration.md)
- 家庭链路 MTU、nftables 规则与 firewall4 持久化验收。[MTU 验证记录](docs/sip-home-mtu-verification.md)
- MicroSIP 的 G.722 协商与媒体验证。[编解码验证记录](docs/microsip-g722.md)

## 使用须知与免责声明

- **合法使用与授权**。请遵守使用地适用的法律法规、电信监管要求、运营商服务协议及 SIM 卡套餐条款，并取得设备、网络和号码权利人的授权。禁止将本项目用于电信诈骗、骚扰电话、垃圾呼叫、冒用或伪造他人身份、未经授权的通信接入，以及规避实名管理或运营商限制等违法违规活动。
- **通话与录音隐私**。`asterisk/extensions.conf` 中的 `MixMonitor` 会在蜂窝出局通话流程中生成混音和上下行录音，文件位于 `/tmp/u30-*.wav`。启用前请依法履行告知、同意及其他适用义务，并妥善保护号码、凭据、话单、录音和通信内容，设置访问权限及保存期限。
- **费用与运行风险**。实际拨号可能产生话费、漫游费及其他运营商费用。配置错误、账号泄露或服务暴露可能造成盗打、隐私泄露、网络中断、设备异常及数据损失。使用者应自行评估风险、备份配置并承担相应费用和运维责任。
- **适配与安全**。仓库内容来自特定设备和网络环境的配置快照及历史排查记录。使用前请替换全部占位符，逐项核对接口、路由、防火墙、认证和媒体设置。示例包含 UDP SIP、关闭 TLS/SRTP 的网关配置及较宽松的网络规则，请按自身环境落实访问控制和传输保护。历史测试结果的适用范围以对应记录为准。
- **紧急通信**。本项目对紧急号码路由、定位、供电保障和持续可用性均无保证，请保留可靠的紧急呼叫方式。
- **第三方权利**。Asterisk、OpenWrt、ALSA、gsm2sip 及相关软件、固件、商标和二进制组件的权利归各自权利人所有，其使用和再分发须遵守相应许可及条款。仓库公开及本说明本身均不构成对第三方内容的额外授权。项目与相关厂商及运营商的关系以其正式声明为准。
- **按现状提供**。在适用法律允许的最大范围内，本仓库的配置、文档、脚本及发布附件均按现状提供，作者和贡献者不作适销性、特定用途适用性、准确性、安全性或持续可用性等明示或默示保证。因使用、修改或分发本项目造成的费用、损失及第三方索赔，作者和贡献者在法律允许范围内不承担责任。依法不得排除或限制的责任按适用法律处理。
