# u30-sip-stack

U30 Pro（中兴 5G CPE，OpenWrt）上的「手机 SIP 拨打电话」那套配置的导出：Asterisk 分机号 + gsm2sip 网关（5G 模组语音通话）+ 网络规则 + 踩坑记录。

导出时间：2026-12-20。来源：U30 Pro（`100.100.10.3`）现行运行配置，N200（`192.168.100.2`）上 SIP 审计备份与防火墙配置。

## 拓扑

```
手机 Linphone / MicroSIP
  ├─ 家庭 Wi-Fi：sip.haly.fun → N200 192.168.100.2:5060 → Tailscale → U30 :5070（transport-home）
  ├─ U30 热点：sip.haly.fun → 192.168.77.1:5060（直连）
  └─ 蜂窝：公网 A 记录 → 主路由端口映射 → N200 → Tailscale → U30
        ↓
U30 本机 Docker `gpt-sip-asterisk`（Asterisk 20.6 arm64，挂载 /opt/u30pro/gpt-sip-asterisk/etc/asterisk）
  分机 1001 / 1003（手机侧），1002（gsm2sip 网关侧）
        ↓  PJSIP 到 127.0.0.1:5060
gsm2sipd（/opt/u30pro/gsm2sip/gsm2sipd，用户 1002，local_port 5062）
        ↓  ALSA 音频 → 5G 模组 AT 拨号
```

## 文件

| 路径 | 来自 U30 / N200 哪里 |
|---|---|
| `asterisk/pjsip.conf` `extensions.conf` `http.conf` `logger.conf` `modules.conf` `sip.conf` | `/opt/u30pro/gpt-sip-asterisk/etc/asterisk/`（容器挂载） |
| `gsm2sip/gateway.conf` `alsa.conf` | `/opt/u30pro/gsm2sip/` |
| `init.d/gsm2sip-u30` `u30-sip` `u30-sip-gateway` | `/etc/init.d/`（procd） |
| `network/u30-firewall.conf` `u30-nft-10-custom-filter-chains.nft` | U30 `/etc/config/firewall`、`/etc/nftables.d/` |
| `network/n200-firewall.conf` `n200-nft-10-gpt-sip-mtu.nft` `n200-nft-91-gpt-sip-mtu.nft.disabled` `n200-sysupgrade.conf` `n200-ROLLBACK.txt` | N200 `/etc/config/firewall`、`/etc/nftables.d/`、`/root/gpt-sip-audit-20261216-225615/` |
| `docs/*.md` | home-lab-ops 技能里的三篇踩坑/验证记录 |

**没放进来**：`gsm2sipd` 二进制（1 MB，ELF arm64）、Asterisk 镜像（`local/gpt-sip:ubuntu22-arm64`）、call-panel 应用（另一套东西，在 `/opt/u30pro/call-panel/`）。

## 占位符（已脱敏，用之前要填）

- `${SIP_PASSWORD_1001}` / `${SIP_PASSWORD_1002}` / `${SIP_PASSWORD_1003}`：三个分机的 password（`pjsip.conf` 的 `[auth100X]`、`gateway.conf` 的 `password=`）——都在 `asterisk/pjsip.conf` 和 `gsm2sip/gateway.conf` 里对应替换。
- `${PUBLIC_IP}`：`pjsip.conf` 的 `external_signaling_address` / `external_media_address`（原来填的是家里公网 IP）。

## 要注意的坑（详见 docs/）

1. `own_number` 撞号会被当环路：`own_number=10086` 时拨 10086 会 488 `Not Acceptable Here`，改成 `1003` 就好。
2. 家庭入口要 `[transport-home]` 的 `symmetric_transport=yes`，改 transport 要在无通话时重启 Asterisk 才生效。
3. SIP 只监听 UDP：TCP connect 被拒不代表公网不通，要发真 SIP 报文看 401。
4. 先确认 Asterisk 在哪儿跑再改 `gateway.conf`：迁移后 U30 本机是现行入口，`server=127.0.0.1` 才对；别拿 N200 旧实例的配置覆盖。
5. `docker ps` 显示的 COMMAND 是 `sleep infinity` 不代表服务没跑，用 `asterisk -rx` 之类 CLI 验证。
6. U30 的 nftables MTU 规则：`iifname br-lan ... udp dport 5060 ip length > 1280` 做 frag-off 置换（N200 上 10-gpt-sip-mtu.nft）；91 那条重复的已 disabled。
