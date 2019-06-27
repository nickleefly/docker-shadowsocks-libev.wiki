Welcome to the docker-shadowsocks-libev wiki!

Start shadowsocks with v2ray-plugin

## install v2ray-plugin
```
cd /etc/shadowsocks-libev/
https://github.com/shadowsocks/v2ray-plugin/releases
dpkg --print-architecture
wget file_for_system
tar -xvzf file_for_system
mv file_for_system v2ray-plugin
rm file_for_system
```

## Shadowsocks over websocket

config.json
```
{
    "server":"0.0.0.0",
    "server_port":80,
    "password":"aSecertPassword",
    "timeout":300,
    "user":"nobody",
    "method":"chacha20-ietf-poly1305",
    "nameserver": "8.8.8.8",
    "fast_open":true,
    "reuse_port":true,
    "no_delay":true,
    "plugin":"/etc/shadowsocks-libev/v2ray-plugin",
    "plugin_opts":"server"
}
```

As we are running shadowsocks on port 80, we need change systemd service to root
In ubuntu, its `/lib/systemd/system/shadowsocks-libev.service`, other OS, please check service shadowsocks-libev status
```
[Service]
Type=simple
EnvironmentFile=/etc/default/shadowsocks-libev
User=root
Group=root
```

Now run `service shadowsocks-libev start`

## run over https


https://github.com/Neilpang/acme.sh/wiki/dnsapi

```
export CF_Key="sdfsdfsdfljlbjkljlkjsdfoiwje"
export CF_Email="xxxx@sss.com"
~/.acme.sh/acme.sh --issue -d 'example.com' -d '*.example.com' --dns dns_cf -k ec-256
~/.acme.sh/acme.sh --issue --dns dns_cf -d subdomain.example.com
```

config-443.json
```
{
    "server":"0.0.0.0",
    "server_port":443,
    "password":"aSecertPassword",
    "timeout":300,
    "user":"nobody",
    "method":"chacha20-ietf-poly1305",
    "nameserver": "8.8.8.8",
    "fast_open":true,
    "reuse_port":true,
    "no_delay":true,
    "plugin":"/etc/shadowsocks-libev/v2ray-plugin",
    "plugin_opts":"server;tls;host=subdomain.example.com;path=/ws;cert=/path-to/.acme.sh/subdomain.example.com/subdomain.example.com.cer;key=/path-to/.acme.sh/subdomain.example.com/subdomain.example.com.key;loglevel=none"
}
```

`nohup  ss-server -c config-443.json 2>1 &`
