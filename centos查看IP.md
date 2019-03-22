查看IP信息

[root@localhost ~]# ip add

1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever

2: enp3s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether 30:5a:3a:09:67:b3 brd ff:ff:ff:ff:ff:ff
    inet 172.16.8.243/24 brd 172.16.8.255 scope global noprefixroute dynamic enp3s0
       valid_lft 7775857sec preferred_lft 7775857sec
    inet6 fe80::7493:9bc5:48e2:fbb1/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever

如无IP信息，编辑网卡配置文件

vi /etc/sysconfig/network-scripts/ifcfg-enp3s0

TYPE=Ethernet
PROXY_METHOD=none
BROWSER_ONLY=no
BOOTPROTO=dhcp
DEFROUTE=yes
IPV4_FAILURE_FATAL=no
IPV6INIT=yes
IPV6_AUTOCONF=yes
IPV6_DEFROUTE=yes
IPV6_FAILURE_FATAL=no
IPV6_ADDR_GEN_MODE=stable-privacy
NAME=enp3s0
UUID=a452abc0-2505-4aa3-82e2-d6daf3c1dcfa
DEVICE=enp3s0
**ONBOOT=no** 此处改为yes

重启网卡
sudo service network restart



