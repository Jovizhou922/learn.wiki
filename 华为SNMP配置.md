snmp-agent 

snmp-agent community read test.com  //设置团体名为test.com,必须包含特殊字符

snmp-agent sys-info version all //打开所有snmp版本，如果不开起V1版本，getif将无法获取OID数据，读取到OID数据后可关闭V1版本

snmp-agent trap enable [trap-type[trap-list]]//缺省情况下禁止发送trap报文。Snmp-agent trap enable命令不带参数表示允许发送所有模块的所有类型的trap报文

snmp-agent target-host trap address udp-domain 172.16.8.243 udp-port 161 params securityname test.com //设置管理机的IP地址为192.168.8.243端口为161，而且“securityname”(即团体名)要与上面的设置一致。

