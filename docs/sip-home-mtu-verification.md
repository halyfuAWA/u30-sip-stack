# SIP 家庭链路 MTU 与 firewall4 持久化验收

- 检查实际 Docker Mounts 再读配置。sip-asterisk 的生效目录是 /srv/sip/asterisk/etc/asterisk，/srv/sip/config 可能是旧副本，不能用它判断运行配置。
- 家庭入口 ${SIP_RELAY_LAN_IP}:5060 DNAT 到 OpenWrt gateway ${GATEWAY_TAILSCALE_IP}:5070。Tailscale MTU 1280 时，带 DF 的大 UDP SIP 请求可能丢弃。限定 br-lan、家庭源网段、入口地址、UDP 5060 和大于1280的 IPv4 报文清 DF，不修改其他业务。
- firewall4 的链内 include 放 /usr/share/nftables.d/chain-pre/mangle_prerouting/10-sip-service-mtu.nft，只写规则正文。不要同时留 /etc/nftables.d 中的同功能 chain 定义，否则重载会重复规则。
- 验收用 fw4 check、实际 firewall reload、nft list chain 核对只一条、计数命中、隧道抓包看到分片和回包。连续重载再查，不能用单独规则语法检查替代完整规则集验证。
- 自定义 /usr/share 文件加入 /etc/sysupgrade.conf，用 sysupgrade -l 核对保留清单。重载验证不等于实机重启或升级验证。
- transport-home 的 symmetric_transport 可能已启用，先查运行状态。有效 Contact 含 x-ast-txp=transport-home 且 OPTIONS Avail 就不能宣称 transport 仍有故障。旧 Unavail Contact 不代表当前家庭注册不可达，不盲删。
- 手机正在使用时不切应用，先用无 UI 的有界 UDP OPTIONS 和服务端 qualify。401 仅证明信令往返，不能声称注册或音频验证通过。ADB nc 可能收到响应后仍不退出，超时后读取响应文件和抓包判断，不反复发起新测试。
