# u30-sip-stack

OpenWrt gateway（中兴 5G CPE，OpenWrt）上的「手机 SIP 拨打电话」那套配置的导出：Asterisk 分机号 + gsm2sip 网关（5G 模组语音通话）+ 网络规则 + 踩坑记录。

导出时间：YYYY-MM-DD。来源：OpenWrt gateway（`${GATEWAY_TAILSCALE_IP}`）现行运行配置，SIP relay host（`${SIP_RELAY_LAN_IP}`）上 SIP 审计备份与防火墙配置。

## 使用须知与免责声明

**本项目仅供学习、技术研究和测试使用。** 请在本人所有或已获明确授权的设备、网络和号码上进行实验，并遵守适用法律法规及运营商服务协议。禁止用于违法违规活动。

本仓库提供个人设备上的 SIP、Asterisk 与蜂窝语音互通配置和排查记录。部署和使用前，请阅读并遵守以下说明。

- **合法使用与授权**。请遵守使用地适用的法律法规、电信监管要求、运营商服务协议及 SIM 卡套餐条款，并取得设备、网络和号码权利人的授权。禁止将本项目用于电信诈骗、骚扰电话、垃圾呼叫、冒用或伪造他人身份、未经授权的通信接入，以及规避实名管理或运营商限制等违法违规活动。
- **通话与录音隐私**。`asterisk/extensions.conf` 中的 `MixMonitor` 会在蜂窝出局通话流程中生成混音和上下行录音，文件位于 `/tmp/u30-*.wav`。启用前请依法履行告知、同意及其他适用义务，并妥善保护号码、凭据、话单、录音和通信内容，设置访问权限及保存期限。
- **费用与运行风险**。实际拨号可能产生话费、漫游费及其他运营商费用。配置错误、账号泄露或服务暴露可能造成盗打、隐私泄露、网络中断、设备异常及数据损失。使用者应自行评估风险、备份配置并承担相应费用和运维责任。
- **适配与安全**。仓库内容来自特定设备和网络环境的配置快照及历史排查记录。使用前请替换全部占位符，逐项核对接口、路由、防火墙、认证和媒体设置。示例包含 UDP SIP、关闭 TLS/SRTP 的网关配置及较宽松的网络规则，请按自身环境落实访问控制和传输保护。历史测试结果的适用范围以对应记录为准。
- **紧急通信**。本项目对紧急号码路由、定位、供电保障和持续可用性均无保证，请保留可靠的紧急呼叫方式。
- **第三方权利**。Asterisk、OpenWrt、ALSA、gsm2sip 及相关软件、固件、商标和二进制组件的权利归各自权利人所有，其使用和再分发须遵守相应许可及条款。仓库公开及本说明本身均不构成对第三方内容的额外授权。项目与相关厂商及运营商的关系以其正式声明为准。
- **按现状提供**。在适用法律允许的最大范围内，本仓库的配置、文档、脚本及发布附件均按现状提供，作者和贡献者不作适销性、特定用途适用性、准确性、安全性或持续可用性等明示或默示保证。因使用、修改或分发本项目造成的费用、损失及第三方索赔，作者和贡献者在法律允许范围内不承担责任。依法不得排除或限制的责任按适用法律处理。

## 拓扑

```
手机 Linphone / MicroSIP
  ├─ 家庭 Wi-Fi：${SIP_DOMAIN} → SIP relay host ${SIP_RELAY_LAN_IP}:5060 → Tailscale → OpenWrt gateway :5070（transport-home）
  ├─ OpenWrt gateway 热点：${SIP_DOMAIN} → ${GATEWAY_HOTSPOT_IP}:5060（直连）
  └─ 蜂窝：公网 A 记录 → 主路由端口映射 → SIP relay host → Tailscale → OpenWrt gateway
        ↓
OpenWrt gateway 本机 Docker `sip-asterisk`（Asterisk 20.6 arm64，挂载 /srv/sip/asterisk/etc/asterisk）
  分机 1001 / 1003（手机侧），1002（gsm2sip 网关侧）
        ↓  PJSIP 到 127.0.0.1:5060
gsm2sipd（/srv/sip/gsm2sip/gsm2sipd，用户 1002，local_port 5062）
        ↓  ALSA 音频 → 5G 模组 AT 拨号
```

## 文件

| 路径 | 来自 OpenWrt gateway / SIP relay host 哪里 |
|---|---|
| `asterisk/pjsip.conf` `extensions.conf` `http.conf` `logger.conf` `modules.conf` `sip.conf` | `/srv/sip/asterisk/etc/asterisk/`（容器挂载） |
| `gsm2sip/gateway.conf` `alsa.conf` | `/srv/sip/gsm2sip/` |
| `init.d/gsm2sip-u30` `u30-sip` `u30-sip-gateway` | `/etc/init.d/`（procd） |
| `network/u30-firewall.conf` `u30-nft-10-custom-filter-chains.nft` | OpenWrt gateway `/etc/config/firewall`、`/etc/nftables.d/` |
| `network/n200-firewall.conf` `n200-nft-10-sip-service-mtu.nft` `n200-nft-91-sip-service-mtu.nft.disabled` `n200-sysupgrade.conf` `n200-ROLLBACK.txt` | SIP relay host `/etc/config/firewall`、`/etc/nftables.d/`、`/root/sip-service-audit-YYYYMMDD-225615/` |
| `docs/*.md` | home-lab-ops 技能里的三篇踩坑/验证记录 |

**没放进来**：`gsm2sipd` 二进制（1 MB，ELF arm64）、Asterisk 镜像（`local/sip-service:ubuntu22-arm64`）、call-panel 应用（另一套东西，在 `/srv/sip/call-panel/`）。

## 占位符（已脱敏，用之前要填）

- `${SIP_PASSWORD_1001}` / `${SIP_PASSWORD_1002}` / `${SIP_PASSWORD_1003}`：三个分机的 password（`pjsip.conf` 的 `[auth100X]`、`gateway.conf` 的 `password=`）——都在 `asterisk/pjsip.conf` 和 `gsm2sip/gateway.conf` 里对应替换。
- `${PUBLIC_IP}`：`pjsip.conf` 的 `external_signaling_address` / `external_media_address`（原来填的是家里公网 IP）。

## 要注意的坑（详见 docs/）

1. `own_number` 撞号会被当环路：`own_number=${PSTN_NUMBER}` 时拨 ${PSTN_NUMBER} 会 488 `Not Acceptable Here`，改成 `1003` 就好。
2. 家庭入口要 `[transport-home]` 的 `symmetric_transport=yes`，改 transport 要在无通话时重启 Asterisk 才生效。
3. SIP 只监听 UDP：TCP connect 被拒不代表公网不通，要发真 SIP 报文看 401。
4. 先确认 Asterisk 在哪儿跑再改 `gateway.conf`：迁移后 OpenWrt gateway 本机是现行入口，`server=127.0.0.1` 才对；别拿 SIP relay host 旧实例的配置覆盖。
5. `docker ps` 显示的 COMMAND 是 `sleep infinity` 不代表服务没跑，用 `asterisk -rx` 之类 CLI 验证。
6. OpenWrt gateway 的 nftables MTU 规则：`iifname br-lan ... udp dport 5060 ip length > 1280` 做 frag-off 置换（SIP relay host 上 10-sip-service-mtu.nft）；91 那条重复的已 disabled。
