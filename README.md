# Kişisel Alan

Burası benim kişisel depo alanım, kendi cihazlarım için kullanıyorum. Seni ilgilendiren bir şey yok, uzatmadan çıkabilirsin.

```json
{
  "dns": {
    "tag": "dns-inbound",
    "servers": [
      "tcp://1.1.1.1"
    ]
  },
  "routing": {
    "rules": [
      {
        "inboundTag": [
          "dns-inbound"
        ],
        "outboundTag": "vless"
      },
      {
        "network": "tcp,udp",
        "port": "53",
        "outboundTag": "dns-outbound"
      }
    ]
  },
  "inbounds": [
    {
      "protocol": "socks",
      "port": 10808,
      "settings": {
        "udp": true
      }
    },
    {
      "protocol": "http",
      "port": 10801
    }
  ],
  "outbounds": [
    {
      "tag": "vless",
      "protocol": "vless",
      "settings": {
        "address": "127.0.0.1",
        "port": 1,
        "id": "6be3e1b2-05e1-46a1-ad36-70aaabaa8d12",
        "encryption": "none"
      },
      "streamSettings": {
        "network": "websocket",
        "wsSettings": {
          "host": "arinc9.alwaysdata.net"
        },
        "sockopt": {
          "dialerProxy": "freedom"
        }
      },
      "mux": {
        "enabled": true,
        "concurrency": -1,
        "xudpConcurrency": 1024,
        "xudpProxyUDP443": "allow"
      }
    },
    {
      "tag": "freedom",
      "protocol": "freedom",
      "settings": {
        "redirect": "185.31.40.15:80"
      }
    },
    {
      "tag": "dns-outbound",
      "protocol": "dns"
    }
  ]
}
```
