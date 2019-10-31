```
version: '3'
services:
  server:
    image: nickleefly/shadowsocks-libev
    ports:
      - "27018:8388/tcp"
      - "27018:8388/udp"
    environment:
      - METHOD=chacha20
      - PASSWORD=password
    restart: always
```