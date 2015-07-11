ネットワーク構築
参考サイト：
http://www.server-world.info/query?os=CentOS_6&p=initial_conf&f=3

`[root@dlp ~]# vi /etc/sysconfig/network-scripts/ifcfg-eth0`
`DEVICE=eth0`
`HWADDR=00:50:43:00:3B:AE`
`TYPE=Ethernet`
`UUID=c1539085-73d7-4455-ac82-88f26464458a`
`# 変更`

`ONBOOT=yes`

`NM_CONTROLLED=yes`
`# 変更`

`BOOTPROTO=none`

`# 以下、追記`

`# サーバーに割り当てるIPアドレス`

`IPADDR=10.0.0.30`
`# サブネットマスク`

`NETMASK=255.255.255.0`
`# デフォルトゲートウェイ`

`GATEWAY=10.0.0.1`
`# DNSサーバーのIPアドレス`

`DNS1=10.0.0.10`
`IPV6INIT=no`
`USERCTL=no`
`[root@dlp ~]# /etc/rc.d/init.d/network restart`

`Shutting down interface eth0:`
`[  OK  ]`

`Shutting down loopback interface:`
`[  OK  ]`

`Bringing up loopback interface:`
`[  OK  ]`

`Bringing up interface eth0:`
`[  OK  ]`

`[root@dlp ~]# chkconfig network on`

`[root@dlp ~]# ifconfig `