# MicroSIP G.722 验证

通过 MicroSIP.exe 命令行传入完整 sip:号码@服务器:端口，随后读日志确认 INVITE。仅使用用户明确授权的测试号码。UIAutomation Invoke、SendMessage 和 SendKeys 可能成功返回却没有发起呼叫。遇到读回号码为空即停止该输入路径，换命令行，不复用坐标。

MicroSIP.ini 使用 UTF-16，退出客户端后备份再编辑。audioCodecs 可设为 G722/16000/1 PCMA/8000/1 PCMU/8000/1。服务端 endpoint 的 allow 顺序同样影响协商，电脑分机使用 allow=g722,alaw,ulaw。

通过 MicroSIP 日志的 audio updated, stream #0: G722 (sendrecv)，以及 Asterisk 两条通道的 NativeFormats: (g722) 验证。G.722 的 SDP 标注 G722/8000 是 RTP 时钟约定，实际音频采样为16 kHz。slin16 转码保持16 kHz，出现 slin@8000 表明链路降成窄带。

挂断后检查 Asterisk 无通道、网关回 IDLE、AT+CLCC 空闲。RTP 包数和 RMS 不能替代用户试听，也不能单独证明蜂窝端宽带。记录最终累计 under/drop，不能仅引用通话前半段的零计数。
