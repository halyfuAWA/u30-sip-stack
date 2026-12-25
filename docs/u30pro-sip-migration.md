# OpenWrt gateway 本机 Asterisk 迁移与三网络 SIP 入口

## WebRTC 注册 403 排查

- 先定位对应 REGISTER 日志。若提示来自 `chan_sip.c`，而账号只在 PJSIP 中，同时 `res_pjsip_transport_websocket.so` 为 `Not Running`，检查旧 chan_sip 抢占 WebSocket `sip` 协议。
- 保留 chan_sip UDP 业务，只在 `sip.conf` 的 `[general]` 设置 `websocket_enabled=no`，备份后执行 `sip reload`，再 `module load res_pjsip_transport_websocket.so`，读取模块状态确认 Running。该配置在重启后继续阻止 chan_sip 注册 WebSocket。
- 用现有账号进行真实 WSS REGISTER，必须验证初次 401、Digest 鉴权后 200，再注销 200。不得把单纯模块加载成功算注册验收，也不应重置账号密码来掩盖协议栈归属问题。

2026-12-14 当天实况，**验收未完成**，别把下面的“已证”当成三网全通。

## 当前接入要求与 DNS 验证

- 用户当前只要求家庭 Wi-Fi 与 OpenWrt gateway 热点两入口，保留同一个 1003 账号，不把 SIP 代理固定为家庭 IP。Linphone 高级设置中的代理为 `sip:${SIP_DOMAIN}`。账号身份 URI 即使含家庭 IP，也不等同于实际代理目的地址，需分别核对。
- 家庭入口为 `${SIP_RELAY_LAN_IP}:5060`，SIP relay host 经 Tailscale 转 OpenWrt gateway；热点入口为 `${GATEWAY_HOTSPOT_IP}:5060`。公网蜂窝入口不属于当前需求，勿据下方历史三网描述重新开启。
- 验证家庭 DNS 时必须覆盖手机实际路径。主路由 LAN DNS 可能经 dns_dispatcher 转 AdGuardHome 3053，单查路由本机 dnsmasq 不足以证明手机得到内网回答。AdGuardHome 配置 `/etc/AdGuardHome/config.yaml` 的 rewrites 已添加 `${SIP_DOMAIN} → ${SIP_RELAY_LAN_IP}`，备份 `/root/agh-before-sip-service-YYYYMMDD-1823.yaml`，回滚需恢复备份并重启服务。
- YYYY-MM-DD 实证手机 `${PHONE_LAN_IP}` 向家庭入口 REGISTER，收到 401 后鉴权获 200，Linphone 1003 显示已连接。OpenWrt gateway 热点 DNS 查询得到 `${GATEWAY_HOTSPOT_IP}`，本轮未切换手机到热点验证注册，也未验双向通话音质。
- 远程组合命令退出非零时逐项回读，不能据整体退出码宣称配置没落地。此次 AdGuardHome rewrite 与服务均已生效，组合命令仍曾非零退出。

## 现行拓扑

- Asterisk 从 SIP relay host 的 `sip-service` 容器迁到 OpenWrt gateway 本机 Docker，容器 `sip-asterisk`（ARM64 Asterisk 20.6）；SIP relay host 旧实例保留作回退。
- `gsm2sipd` 注册到 `127.0.0.1:5060`（`user=1002`、`local_port=5062`）；`gateway.conf` 现为 `own_number=1003`（不再是 ${PSTN_NUMBER}）、`codec=both`、16 kHz。OpenWrt gateway 监听 SIP 5060 / 5062 / 5070。
- 主人定的三网络入口（手机不装 Tailscale，统一填 `${SIP_DOMAIN}:5060`，靠 DNS 分流）：
  - 家庭 Wi-Fi → 家里 DNS 指到 SIP relay host `${SIP_RELAY_LAN_IP}:5060`，SIP relay host 经 Tailscale 转 OpenWrt gateway `:5070`；
  - OpenWrt gateway 热点 → OpenWrt gateway DNS 把域名指到 `${GATEWAY_HOTSPOT_IP}:5060`，直连局域网；
  - 蜂窝数据 → 域名公网 A 记录 → 主路由端口映射 → SIP relay host → Tailscale → OpenWrt gateway。公网 AAAA 当时是过期 IPv6，蜂窝探测超时，要删或修正。
- 已证：OpenWrt gateway 热点下 1003 注册成功并拨通 ${PSTN_NUMBER}（17:00 主人「已经通了」）；家庭入口和公网入口都收到 SIP 401；Asterisk 内置 600 回声可通。
- 未证/仍坏：家庭 Wi-Fi 显示已连但没声音（20:24）、蜂窝连不上、1003 注册不稳，最后手机离线 `1003 Unavail`。

## 家庭 Contact 传输选择与验收

- 家庭 DNAT 为 SIP relay host `${SIP_RELAY_LAN_IP}:5060 → OpenWrt gateway:5070`，同一个 1003 账号还使用热点的 5060。遇到注册成功而 Contact `Unavail`，抓取主动 OPTIONS 的实际源端口。源端口 5060 的包无法匹配家庭注册建立的 5070 NAT 回程。
- 在 `[transport-home]` 设置 `symmetric_transport=yes`，让新 REGISTER 的动态 Contact 保存 `x-ast-txp=transport-home`。保留多入口时按收到 REGISTER 的传输发送后续请求。修改前备份完整现行配置并保留属主与权限。
- transport 默认 `allow_reload=false`，需在无通话时重启 Asterisk，再用 `core show uptime` 和 `pjsip show transport transport-home` 验证实际重启与 `symmetric_transport=true`。客户端重新 REGISTER 后检查新 Contact 的传输标记，旧缓存可能继续 `Unavail`。
- 验收须同时看到新 Contact `Avail`、OpenWrt gateway:5070 的 OPTIONS 与手机 `200 OK` 回包，以及真实手机拨号的接通话单和双向增长的 RTP 计数。RTP 收发计数不能代替用户试听音质。
- SIP relay host 实测没有 `timeout` 命令，抓包用 `tcpdump ... & p=$!; sleep 7; kill -INT "$p"; wait "$p"` 有界运行，并检查 stderr 和远端退出码。Paramiko 外层退出 0 可能掩盖远端命令缺失。
- 修正后的家庭实测得到 1003→${PSTN_NUMBER} `ANSWERED` 32 秒，双方 RTP 持续增长、统计丢包 0，新 Contact 连续五次 OPTIONS 均可达。配置回退备份位于 OpenWrt gateway `/root/pjsip.conf.bak-gpt-home-transport-YYYYMMDD-2249`，恢复至 `/srv/sip/asterisk/etc/asterisk/pjsip.conf` 后在无通话时重启 Asterisk。用户试听仍待确认。
- YYYY-MM-DD 晚：主人 07:41 自述家庭局域网与热点各打一通、「声音是有了」（本人报告，未另做仪器验证）；22:12 再报家庭局域网打不了，用上文 `symmetric_transport` 处理后 22:41 主人确认「可以了」。公网蜂窝入口已不需要：17:10 停用主路由 `sip_service_signal`/`sip_service_rtp`/`gpt_u30_sip`/`gpt_u30_rtp` 四条映射（备份 `/root/firewall-before-sip-service-YYYYMMDD-1710`，恢复即把四项 `enabled` 设回 1 并重载），家庭 5060→SIP relay host→5070 与热点入口保留；重载时报了已有的 `firewall.nat6`/`ethernet_ttl` 脚本错误，未改。公网扫描打出的 NOTICE 日志在映射关闭、UDP conntrack 过期后停止增长。

## 坑

1. **`own_number` 撞号会被当环路**：`own_number=${PSTN_NUMBER}` 时拨 ${PSTN_NUMBER} 网关回 `488 Not Acceptable Here` + Q.850 cause=58，Linphone 把它显示成「不兼容的媒体参数」；改成 1003 后同一通能拿到 180 Ringing。改完用真实 INVITE 或网关日志验证，别看客户端报错文案。
2. **通话中别并发查 AT**：gsm2sip 自己用 `atd` 通道读 CLCC，验收用被动日志，不发并发 AT。并发查询导致空轮询的说法尚未证实，不要当已知根因。已实测 `AT+CHUP` 返回 `ok=0,busy=1` 后，SIP 零通话但基带仍 ACTIVE；仅在暂停网关轮询后手动 CHUP 才清理成功。AT 传输应对明确 busy 拒绝作有限重试，不对超时或未知错误盲目重拨。源码里 `reason 4` 是「CLCC 记录消失」，不是运营商失败码。

   真机验证要分别记录 SIP 接通、网关 RTP 收发/播放计数和最终 CLCC 空。直接从 SIP relay host tailnet 地址访问 OpenWrt gateway `:5070` 会收到 transport-home 的 SDP `${SIP_RELAY_LAN_IP}`，这个专用直连测试需单独验证媒体路由，不能由此断言正常家庭客户端也有同一故障。SIP relay host 本机访问自己的 LAN `:5060` 不一定走 PREROUTING DNAT，可能命中旧实例。
3. **SIP 只监听 UDP**：TCP connect 拒绝不等于公网不通；发真 SIP 报文看有没有 401 才算可达。
4. **先确认 Asterisk 在哪，再动 gateway.conf**：迁移后 OpenWrt gateway 本机就是现行入口，`server=127.0.0.1` 是正确值；当天两次把迁移前的 `100.100.10.2` 当现行、从旧备份恢复配置，造成 ${PSTN_NUMBER} 连返 488。Telegram 主线和自催 cron 同时改同一台机器时更要先回读现场。
5. **不要拿旧归档覆盖现行配置**：SIP relay host 的导出副本比运行配置旧，分机凭据可能不同；从运行中的实例读完整配置再迁移。
6. **`docker ps` 的 COMMAND 是 `sleep infinity` 不代表服务没在跑**：进程可能是 exec 进去的，用 `asterisk -rx` 之类 CLI 验证。

## 调试日志

关闭 GSM 轮询输出时同时去掉 /etc/init.d/gsm2sip-u30 的 --verbose 和环境变量 MOpenWrt gateway0_VERBOSE=1。仅去掉参数仍每秒打印 CLCC。无通话时重启网关，按新 PID 检查轮询日志和 1002 注册。Asterisk 单独检查 logger show channels、core show settings 与 cdr show status，控制台列有 VERBOSE 时仍需看实际 verbosity。

运行日志的内存上限采用独立 tmpfs `/dev/shm/u30-log`（2097152 字节），logger.conf 仅启用 `/dev/shm/u30-log/errors.log => warning,error`。宿主 `/etc/init.d/u30-logcap` 启动 `/srv/sip/u30-logcap.sh`，每五秒检查、达到 1 MiB 时保留 `.1` 并 logger reload；tmpfs 硬上限防止检查间隔内突发增长。用 nsenter 进入容器挂载命名空间，容器换 PID 后重建挂载。保留话单和录音落盘。回滚配置备份 `/root/u30-logcap-YYYYMMDD-215221/logger.conf`，停用 logcap 服务前先恢复 logger.conf 并 reload。当前轮换测试 `.1` 含原错误记录和补齐换行，未删除真实错误。

排查写入时结合文件 mtime 与大小，等长覆盖不会体现在大小增量。曾实测 DSH 的 mobile-empty-workspaces.json 与 mobile-empty-sessions.json（各32字节）在20秒窗口内更新；不能据文件小就断言物理写入同样小，也不要在电话日志任务里直接改 DSH。

## 部署笔记

- Debian Bullseye/Bookworm 容器里 apt 没有 asterisk 候选；用官方 ARM64 Asterisk 镜像起实例成功。
- 内存参考：SIP relay host 旧 Asterisk 约 32.7 MiB，OpenWrt gateway 上 `gsm2sipd` 约 3.2 MiB；迁移时 OpenWrt gateway 余量约 455 MiB。

## 2026-12-15/16 续修记录

- `AT+CHUP` 遇明确 `busy` 的有限重试已写进 `modem_u30.c` 并部署：网关 sha256 `b5cd241db747e0cc8dd99c0bac4d316be128db2a14713e56fd8f6dd610387049`，前版备份 `/srv/sip/gsm2sip/gsm2sipd.bak-gpt-before-busy-YYYYMMDD`（更早 `...bak-gpt-active-20261215-2354`）。C 模拟测试「busy twice then accepted」在 OpenWrt gateway 上 PASS。
- 独立 SIP 客户端（不经主人手机）直拨 ${PSTN_NUMBER} 连续多通：401→100→180→200，RTP 双向（tx≈892 / rx≈884–885），BYE 后归零；Asterisk `0 active channels`，网关 running。
- 仍未验收：真实手机的三网络入口、双向可听音质。
