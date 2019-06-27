## shadowsocks-libev with v2ray-plugin

```
version: '3'

services:
  nginx:
    image: nickleefly/nginx-proxy-google
    restart: unless-stopped
    volumes:
      - ./conf:/etc/nginx/conf.d
      - /home/nickleefly/.acme.sh:/etc/nginx/acme
    ports:
      - "80:80"
      - "443:443"
    links:
      - shadowsocks-libev
    restart: always
  shadowsocks-libev:
    container_name: shadowsocks-libev
    image: nickleefly/shadowsocks-libev:3.3.0-1.1.0
    ports:
      - "10001:8388"
    environment:
      - PASSWORD=password
      - METHOD=chacha20
      - ARGS=--plugin v2ray-plugin --plugin-opts server; -u
    restart: always
```

## nginx conf

```
server {
    listen 443 ssl;
    server_name subdomain.xiuyu.li;

    ssl_certificate /etc/nginx/acme/subdomain.xiuyu.li/fullchain.cer;
    ssl_certificate_key /etc/nginx/acme/subdomain.xiuyu.li/subdomain.xiuyu.li.key;
    ssl_session_timeout  10m;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;

    location / {
        proxy_redirect off;
        proxy_http_version 1.1;
        proxy_pass shadowsocks-libev:8388;     # Port of v2ray-plugin
        proxy_set_header Host $http_host;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```