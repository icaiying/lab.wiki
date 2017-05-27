* shadowsocks-libev
* dnsmasq-full
* iptables (with ipset and mark modules)

## 安装步骤
### 安装shadowsocks-libev
直接可以从 openwrt-shadowsocks 下载编译好的 release 版本。[LINK](https://github.com/shadowsocks/openwrt-shadowsocks/releases)

找到路由器对应的软件包，[LINK](https://dl.bintray.com/aa65535/opkg/shadowsocks-libev/3.0.6/OpenWrt/mvebu/)
* libmbedtls_2.4.2-1_mvebu.ipk
* libsodium_1.0.12-1_mvebu.ipk
* libudns_0.4-1_mvebu.ipk
* shadowsocks-libev_3.0.6-1_mvebu.ipk

`opkg install xxx.ipk`

### 配置/etc/shadowsocks.json
```json
{
  "server": "{address}",
  "server_port": "{port}",
  "password": "{password}",
  "local_port": "1080",
  "method": "aes-256-cfb"
}
```

### 配置 shadowsocks 启动脚本
/etc/init.d/shadowsocks
```bash
#!/bin/sh /etc/rc.common

START=95
SERVICE_USE_PID=1
SERVICE_WRITE_PID=1
SERVICE_DAEMONIZE=1

CONFIG=/etc/shadowsocks.json

start() {
        service_start /usr/bin/ss-redir -c $CONFIG -b 0.0.0.0
        service_start /usr/bin/ss-tunnel -c $CONFIG -b 0.0.0.0 -l 5353 -L 8.8.8.8:53 -u
}

stop() {
        service_stop /usr/bin/ss-redir
        service_stop /usr/bin/ss-tunnel
}
```

```bash
# 激活开机自启动
/etc/init.d/shadowsocks enable
# 立即启动 shadowsocks
/etc/init.d/shadowsocks start
```

### 安装 dnsmasq-full 和 ipset
```bash
opkg update
opkg remove dnsmasq
opkg install dnsmasq-full
opkg install ipset
```

* OpenWrt 默认的dnsmasq包并不包含 ipset 支持，需安装dnsmasq-full

### 配置 ipset
进入 LuCI -> Network -> Firewall -> Custom Rules，加入以下规则（规则中的 `1080` 是shadowsocks的本地端口，根据自己设置修改）。

__对应的更改的是 `/etc/firewall.user` 文件__
```bash
# 创建名为gfwlist，格式为iphash的集合
ipset -N gfwlist iphash
# 匹配gfwlist中ip的nat流量均被转发到shadowsocks端口
iptables -t nat -A PREROUTING -p tcp -m set --match-set gfwlist dst -j REDIRECT --to-port 1080
# 匹配gfwlist中ip的本机流量均被转发到shadowsocks端口
iptables -t nat -A OUTPUT -p tcp -m set --match-set gfwlist dst -j REDIRECT --to-port 1080
```

### 配置 dnsmasq-full

修改 /etc/dnsmasq.conf，在文末加入 conf-dir=/etc/dnsmasq.d
`echo 'conf-dir=/etc/dnsmasq.d' >> /etc/dnsmasq.conf`

新建目录 /etc/dnsmasq.d，通过[gfwlist2dnsmasq_python](https://github.com/cokebar/gfwlist2dnsmasq_python)生成 dnsmasq_list.conf 到该目录。
```bash
# openwrt
mkdir /etc/dnsmasq.d

# local
git clone https://github.com/cokebar/gfwlist2dnsmasq_python.git
cd gfwlist2dnsmasq_python
python gfwlist2dnsmasq.py

# transfer file to openwrt config folder
scp dnsmasq_list.conf root@192.168.1.1:~/etc/dnsmasq.d/
```

其中，dnsmasq_list.conf 的格式为
```bash
# 使用不受污染的DNS解析该域名,可以将此IP改为自己使用的DNS服务器
server=/google.com/127.0.0.1#5353
# 将解析出来的IP保存到名为gfwlist的ipset表中
ipset=/google.com/gfwlist
```

重启 dnsmasq
`/etc/init.d/dnsmasq restart`


## FAQ
Q: 如何查询自己路由器的类型?

A: 下载固件的地址中其实有，比如 WRT1900ACS 的固件地址 `https://downloads.openwrt.org/chaos_calmer/15.05.1/mvebu/generic/openwrt-15.05.1-mvebu-armada-385-linksys-shelby-squashfs-factory.img`

## Useful Link
* [Replacing Dropbear by openssh-server](https://wiki.openwrt.org/inbox/replacingdropbearbyopensshserver)