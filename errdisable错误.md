当思科系统检测到端口出现错误时，为避免进一步对整个网络造成损害，将出现错误的端口进行屏蔽，端口状态会变为errdisable，此时数据也就无法进行转发了。
查阅网络资料得知造成端口errdisable的原因有多种
**********************************************************************************************************************

1. duplex mismatch (双工不匹配)
2. port-channel misconfiguration（端口信道配置错误）
3. Bridge Protocol Data Unit (BPDU) Guard violation（违反BPDU防卫特性<BPDU Guard>）
4. UniDirectional Link Detection (UDLD) condition (单向链路检测<UDLD>)
5. late-collision detection（检测到后期冲突）
6. link-flap detection（链路振荡）
7. security violation（违反安全策略）
8. Port Aggregation Protocol (PAgP) flap（端口聚合协议振荡）
9. Layer 2 Tunneling Protocol (L2TP) Guard（2层隧道协议<L2TP>守护）
10. DHCP snooping rate-limiting（DHCP侦听速率限制）
11. EtherChannel guard detects a misconfigured EtherChannel（链路汇聚防卫检测到错误配置）

***********************************************************************************************************************
#sh int status 查看端口状态
如果出现了接口状态为err-disable
#show errdisable detect 接口产生err-disable的原因

udld Enabled

bpduguard Enabled

security-violatio Enabled

channel-misconfig Enabled

psecure-violation Enabled

dhcp-rate-limit Enabled

unicast-flood Enabled

vmps Enabled

pagp-flap Enabled

dtp-flap Enabled

link-flap Enabled

l2ptguard Enabled

gbic-invalid Enabled

loopback Enabled

dhcp-rate-limit Enabled

unicast-flood Enabled

常见的原因一般有udld,bpduguard,link-flap以及loopback等

#show interfaces status err-disabled 命令能查看触发err-disable的原因

如需将端口errdisable状态立即恢复正常状态，可在接口模式下使用shutdown,no shutdown进行手动的激活。在缺省配置下，一旦接口被置为err-disable,IOS将不会试图恢复接口。
#show errdisable recovery 查看哪些原因导致errdisable配置自动恢复
udld Disabled

bpduguard Enabled

security-violatio Disabled

channel-misconfig Disabled

vmps Disabled

pagp-flap Disabled

dtp-flap Disabled

link-flap Disabled

l2ptguard Disabled

psecure-violation Disabled

gbic-invalid Disabled

dhcp-rate-limit Disabled

unicast-flood Disabled

loopback Disabled

Timer interval: 300 seconds

Interfaces that will be enabled at the next timeout:

Interface Errdisable reason Time left（sec）

（config）#errdisable recovery cause bpduguard 出现errdisable后自动恢复的项
（config）#errdisable recovery interval ?恢复时间

sw1#udld reset 如果产生err-disable的原因是udld,可用此命令
