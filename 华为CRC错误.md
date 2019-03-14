CRC错误

<S5700>dis int bri 查看端口状态显示G0/0/18 inerrors

PHY: Physical

*down: administratively down 

(l): loopback
(s): spoofing
(E): E-Trunk down
(b): BFD down
(e): ETHOAM down
(dl): DLDP down
(d): Dampening Suppressed
InUti/OutUti: input utility/output utility
Interface                   PHY   Protocol InUti OutUti   inErrors  outErrors
GigabitEthernet0/0/18       up    up       2.10%  0.24%     214643          0

<S5700>dis int g0/0/18 查看接口信息

GigabitEthernet0/0/18 current state : UP
Line protocol current state : UP
Description:Connect To C2960-05->G0/2
Switch Port, PVID :    1, TPID : 8100(Hex), The Maximum Frame Length is 1600
IP Sending Frames' Format is PKTFMT_ETHNT_2, Hardware address is 4846-fbed-cc60
Current system time: 2019-03-14 08:20:28+08:00
Port Mode: COMMON COPPER
Speed : 100,    Loopback: NONE
Duplex: FULL,   Negotiation: DISABLE
Mdi   : AUTO,   Flow-control: DISABLE
Last 300 seconds input rate 1892816 bits/sec, 452 packets/sec
Last 300 seconds output rate 3607032 bits/sec, 492 packets/sec
Input peak rate 18984176 bits/sec, Record time: 2019-03-13 11:36:40
Output peak rate 82721128 bits/sec, Record time: 2019-03-13 14:30:32
Input:  20006304 packets, 3765982437 bytes
  Unicast:                   19831060,  Multicast:                       60849
  Broadcast:                    19670,  Jumbo:                               0
  Discard:                          0,  Pause:                               0

  Total Error:                 218949
  CRC:                          94695,  Giants:                              0
  Jabbers:                         30,  Fragments:                      124224
  Runts:                            0,  DropEvents:                          0
  Alignments:                       0,  Symbols:                             0
  Ignoreds:                         0,  Frames:                              0
                                          
Output:  33940500 packets, 27840785273 bytes
  Unicast:                   24038256,  Multicast:                     6959561
  Broadcast:                  2942683,  Jumbo:                               0
  Discard:                          0,  Pause:                               0

  Total Error:                      0
  Collisions:                       0,  ExcessiveCollisions:                 0
  Late Collisions:                  0,  Deferreds:                           0
  Buffers Purged:                   0

    Input bandwidth utilization threshold : 90.00%
    Output bandwidth utilization threshold: 90.00%
    Input bandwidth utilization  : 1.89%
    Output bandwidth utilization : 3.61%

设备两端端口双工及速率、协商模式不匹配可能导致CRC错误，但多为物理线路质量造成，可先检查接口配置，再检查物理线路