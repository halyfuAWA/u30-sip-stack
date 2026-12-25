# u30-sip-stack

OpenWrt gateway（中兴 5G CPE，OpenWrt）上的「手机 SIP 拨打电话」那套配置的导出：Asterisk 分机号 + gsm2sip 网关（5G 模组语音通话）+ 网络规则 + 踩坑记录。

导出时间：YYYY-MM-DD。来源：OpenWrt gateway（`${GATEWAY_TAILSCALE_IP}`）现行运行配置，SIP relay host（`${SIP_RELAY_LAN_IP}`）上 SIP 审计备份与防火墙配置。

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
