使用Getif获取OID码，主界面Host name 填入网络设备IP地址、SNMP Parameters Read 处填入community数据，读取信息后在MBrowser页获取OID值；

Zabbix-配置-主机-创建主机，进入新建主机页在SNMP接口项填入网络设备IP地址后保存，在主机页点击监控项-创建监控项，在监控项页面配置相关参数，名称自定义、类型SNMPv2客户端（选择网络设备对应开启的版本），键值可自定（名称最好符合监控内容），SNMP OID处填入之前用Getif获取的OID值，SNMP Community填入与交换机配置的相同Community值（很重要，必须一致）；点击进程，如监控网络流量，选择自定义倍数-参数“8”，添加一项设置为“每秒更改”；创建图形-名称自定-监控项处选择刚才创建的监控项。