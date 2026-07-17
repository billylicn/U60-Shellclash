# U60-Shellclash
用于中兴U60的clash配置，魔改自kanoqwq的配置，使用tproxy+tun混合模式

## 安装前配置
### 关闭LAN的ipv6分配
‘ 
uci set dhcp.lan.ra='disabled'
uci set dhcp.lan.dhcpv6='disabled'
uci commit dhcp
/etc/init.d/odhcpd restart
’

### 屏蔽系统更新

请一定先查询并备份原来的值
‘
uci get zwrt_common_info.common_config.wa_inner_version
uci get zwrt_common_info.common_config.integrate_version
’
然后屏蔽更新（原理是把设备号改成中兴不认识的）
‘
uci set zwrt_common_info.common_config.wa_inner_version='BD_CNMU5250NOUPDATEB27'
uci set zwrt_common_info.common_config.integrate_version='CN_ZTE_MU5250NOUPDATEB27' 
uci commit
’
