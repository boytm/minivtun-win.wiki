## Windows 搭建防污染 DNS 服务器
这里我们采用 go 开发的 dnscrypt-proxy 搭建本地防污染的 DNS 服务器。
跨平台的 unbound 只支持搭建 dnscrypt 的服务， dnsmasq 不支持 windows，

* 下载二进制 https://github.com/jedisct1/dnscrypt-proxy/releases/download/2.0.14/dnscrypt-proxy-win32-2.0.14.zip ，并解压

* 下载配置 https://github.com/boytm/minivtun-win/releases/download/v0.1/dnscrypt-proxy_config.zip 并解压后放置在在程序 dnscrypt-proxy.exe 所在目录

dnscrypt-proxy.toml 是 dnscrypt-proxy.exe 运行配置，里面定义了 DNScrypt 服务器

forwad-rules.txt 定义了常见的 中国域名，会转发给 114.114.114.114 作解析，而其它域名会走 DNScrypt。其缓存策略是： 转发不会缓存，走 DNScrypt 的有缓存。此域名列表来自 https://github.com/felixonmars/dnsmasq-china-list 项目。

* 以管理员运行 service-install.bat 脚本，将 dnscrypto-proxy 注册为服务，并启动该服务
```cmd
service-install.bat
```

* 配置本地网络连接属性，使用 127.0.0.1 作为 DNS 服务器

## 添加中国大陆路由
* 下载 https://raw.githubusercontent.com/sabersalv/freedom-routes/dist/windows.zip 并解压，此路由表来自 https://github.com/SaberSalv/freedom-routes 项目。

* 以管理员运行 routes-up.bat 脚本，添加中国大陆路由表进系统。 
```cmd
 routes-up.bat
```
注意：添加大陆路由表 操作 必须在启动 VPN 之前运行

## 运行 VPN
假定，服务器外网 IP 是 2.2.2.2 ，minivtun 监听 UDP 端口 40000， minivtun 内网 IP 是 10.7.0.1 ；客户端默认网关是 192.168.1.1，想分配内网 IP 是 10.7.0.59 ；minivtun 加密方式是 aes-256-cbc，密码是 passwd 

启动一个管理员命令行，进入 minivtun 目录，并运行
```cmd
python tun.py -r 2.2.2.2:40000 -a 10.7.0.59/255.255.255.0 -e passwd
```

## 修改默认网关

启动一个管理员命令行，运行
```cmd
route change 0.0.0.0 mask 0.0.0.0 10.7.0.1
```

## 退出 VPN
* 恢复默认网关为 192.168.1.1，启动一个管理员命令行，运行
```cmd
route change 0.0.0.0 mask 0.0.0.0 192.168.1.1
```

* 结束 VPN 程序，在 tun.py 命令行里面按 CTRL+C 即可

* 删除中国大陆路由（可选操作，并不会影响自己上网行为），以管理员运行 routes-down.bat 脚本

## 已知问题：
win10 下 NIDS6 tap 网卡，在启动 VPN （包括 OpenVPN ）后，第二次再启动 VPN 如果修改 tap 网卡 IP 地址会导致地址修改失败，VPN 不能正常运行。解决办法是禁用网卡，并重新启用网卡以清除网卡残留 IP 地址，清除后正常启动 VPN 即可。
