# U60-ShellClash

用于中兴 U60 的 Clash 配置，魔改自 kanoqwq 的配置，使用 TProxy + TUN 混合模式。

## 安装前配置

### 关闭 LAN 的 IPv6 分配

```sh
uci set dhcp.lan.ra='disabled'
uci set dhcp.lan.dhcpv6='disabled'
uci commit dhcp
/etc/init.d/odhcpd restart
```

### 屏蔽系统更新

请一定先查询并备份原来的值：

```sh
uci get zwrt_common_info.common_config.wa_inner_version
uci get zwrt_common_info.common_config.integrate_version
```

然后屏蔽更新，原理是把设备版本号改成中兴服务器不认识的值：

```sh
uci set zwrt_common_info.common_config.wa_inner_version='BD_CNMU5250NOUPDATEB27'
uci set zwrt_common_info.common_config.integrate_version='CN_ZTE_MU5250NOUPDATEB27'
uci commit
```
