
---

# WireGuard + Pi-hole + Unbound
![WireGuard](https://www.wireguard.com/img/wireguard.svg)
![Pi-hole](https://wp-cdn.pi-hole.net/wp-content/uploads/2018/06/cropped-mug-2018-05-patreon.png)

---

## 🚀 Overview

This project is based on **Pi-hole** and **Unbound** as a recursive DNS server inside your home network, plus the ability to connect from outside via **WireGuard VPN**.

---

## ✅ What this setup is useful for

* 🏠 Home usage
* 🚫 Blocking ads on all devices
* 🔒 Private DNS requests
* 📱 Protection on public Wi-Fi (VPN tunnel)
* 👨‍👩‍👧‍👦 Protecting family members from intrusive ads

---

## ❌ This setup is NOT suitable if you need

* 🌍 Changing geolocation
* 🎭 Hiding your IP from websites
* 🕵️ Full anonymity (consider the Tor project)

---

# 📊 Pi-hole Capabilities

### **Blocks**

* 🟢 Ad banners
* 🟢 Pop-up ads
* 🟢 Trackers (Google Analytics, Facebook Pixel)
* 🟢 Ad domains (doubleclick.net, ads.yahoo.com, etc.)
* 🟢 Mobile ads in apps (partial)
* 🟢 Ads in games (partial)
* 🟢 Smart TV ads (partial)

### **Does NOT block**

* 🔴 YouTube ads
* 🔴 Twitch ads (built into stream)
* 🔴 Spotify ads (in-app)
* 🔴 Hulu/Netflix promo screens
* 🔴 Facebook/Instagram sponsored posts
* 🔴 Reddit promoted posts
* 🔴 Twitter/X promoted tweets

---

# 🏗️ Installation

## 1. Create directory structure

```sh
mkdir -p wireguard-pihole/{wireguard/config,pihole/etc-pihole,pihole/etc-dnsmasq.d,unbound}
```

Use `env.template` to generate your `.env`, or edit `docker-compose.yml` directly.

---

## 2. Download root hints for Unbound

```sh
wget https://www.internic.net/domain/named.root -O unbound/root.hints
```

---

## 3. Create Unbound configuration

```sh
cat > unbound/unbound.conf << 'EOF'
# (your config unchanged)
[... your Unbound config exactly as before ...]
EOF
```

---

## 4. Start services

```sh
docker compose up -d
```

---

# 🛑 Blocklists

Recommended lists:

* [https://firebog.net/](https://firebog.net/)
* [https://github.com/hagezi/dns-blocklists](https://github.com/hagezi/dns-blocklists)

---

# 🔐 WireGuard Client Management

## Add a client

```sh
docker exec wireguard /app/add-peer
```

## Add client with custom name

```sh
docker exec wireguard /app/add-peer-with-name "iphone-john"
docker exec wireguard /app/add-peer-with-name "laptop-work"
```

## List clients

```sh
# Full list
docker exec wireguard wg show

# Detailed info
docker exec wireguard wg show wg0

# Config files
docker exec wireguard ls -la /config/peer*

# QR code for a specific client
docker exec wireguard /app/show-peer 1
docker exec wireguard /app/show-peer 2
```

---

## Get QR code

```sh
# Base64 of QR PNG
docker exec wireguard cat /config/peer1/peer1.png | base64

# Show QR in terminal
docker exec wireguard qrencode -t ansiutf8 < /config/peer1/peer1.conf

# Copy config files
docker cp wireguard:/config/peer1/peer1.conf ~/peer1.conf
docker cp wireguard:/config/peer1/peer1.png ~/peer1-qr.png
```

---

## Remove client

```sh
# 1. Find PublicKey
docker exec wireguard cat /config/peer3/publickey-peer3

# 2. Edit wg0.conf
docker exec -it wireguard nano /config/wg0.conf

# Remove corresponding [Peer] block

# 3. Delete peer directory
sudo rm -rf ./wireguard/config/peer3

# 4. Restart WireGuard
docker compose restart wireguard

# 5. Verify
docker exec wireguard wg show wg0
```

---

# 🧰 Useful Commands

```sh
# Active connections
docker exec wireguard wg show wg0 endpoints

# Traffic stats
docker exec wireguard wg show wg0 transfer

# Handshake times
docker exec wireguard wg show wg0 latest-handshakes

# Logs
docker compose logs wireguard | tail -50

# Check interface
docker exec wireguard ip a show wg0
```

---

# 📤 Exporting Config Files

### QR code

```sh
docker exec wireguard /app/show-peer 1
docker cp wireguard:/config/peer1/peer1.png ~/Desktop/
```

### .conf file

```sh
docker cp wireguard:/config/peer2/peer2.conf ~/Desktop/laptop.conf
```

---

# 📚 Useful Links

### WireGuard

* [https://www.wireguard.com/](https://www.wireguard.com/)
* [https://github.com/linuxserver/docker-wireguard](https://github.com/linuxserver/docker-wireguard)

### Pi-hole

* [https://docs.pi-hole.net/](https://docs.pi-hole.net/)
* [https://hub.docker.com/r/pihole/pihole](https://hub.docker.com/r/pihole/pihole)

### Unbound

* [https://en.wikipedia.org/wiki/Unbound_(DNS_server)](https://en.wikipedia.org/wiki/Unbound_%28DNS_server%29)
* [https://hub.docker.com/r/klutchell/unbound](https://hub.docker.com/r/klutchell/unbound)

---

# ❤️ Donate

* [https://pi-hole.net/donate/#donate](https://pi-hole.net/donate/#donate)
* [https://www.wireguard.com/donations/](https://www.wireguard.com/donations/)

---
