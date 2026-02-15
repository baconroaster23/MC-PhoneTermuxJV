# MC-PhoneTermuxJV
# Minecraft Java Server on Android (Termux + Ubuntu Method)

This repository documents how to run a Minecraft Java Edition server on Android using Termux and a proot Ubuntu environment, and how to expose it to the internet using a tunnel service.

This setup is intended for testing, small private servers, and educational purposes. It is not recommended for large public production servers due to device limitations.

---

# 1. Scope and Use Cases

Suitable for:

* Small private servers (2–5 players)
* Plugin or configuration testing
* Learning Linux server management
* Temporary multiplayer sessions

Not suitable for:

* Large public servers
* Heavy modpacks
* Long-term 24/7 hosting
* High player counts

---

# 2. System Requirements

## Minimum

* 4 GB RAM
* Quad-core CPU
* 5 GB free storage
* Stable internet connection

## Recommended

* 6 GB RAM or more
* Octa-core CPU
* 10 GB free storage
* Reliable Wi-Fi connection
* Good device cooling

---

# 3. Required Software

## Termux

Install from F-Droid (Play Store version is deprecated):

https://f-droid.org/packages/com.termux/

## Termux API (optional)

https://f-droid.org/packages/com.termux.api/

## Tunnel Service (for public access)

Recommended options:

* https://playit.gg
* https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/
* https://ngrok.com

Playit.gg is recommended for Minecraft because it provides stable TCP forwarding.

---

# 4. Initial Termux Setup

Open Termux and run:

```
pkg update && pkg upgrade -y
pkg install git wget curl proot tar nano -y
termux-setup-storage
```

---

# 5. Install Ubuntu Environment

Install proot-distro:

```
pkg install proot-distro -y
```

Install Ubuntu:

```
proot-distro install ubuntu
```

Enter Ubuntu:

```
proot-distro login ubuntu
```

Update system:

```
apt update && apt upgrade -y
```

---

# 6. Install Java

Inside Ubuntu:

```
apt install openjdk-21-jdk -y
```

Verify:

```
java -version
```

---

# 7. Install Minecraft Server

Create directory:

```
mkdir ~/minecraft
cd ~/minecraft
```

Download Paper server from:

https://papermc.io/downloads

Then:

```
wget <DOWNLOAD_LINK>
mv paper*.jar server.jar
```

Start once:

```
java -Xms1G -Xmx2G -jar server.jar nogui
```

---

# 8. Accept EULA

```
nano eula.txt
```

Change to:

```
eula=true
```

---

# 9. Optional: Enable Offline Mode

```
nano server.properties
```

Change:

```
online-mode=true
```

to:

```
online-mode=false
```

For public servers, use an authentication plugin.

---

# 10. Run Server

```
java -Xms1G -Xmx2G -jar server.jar nogui
```

Do not allocate all device RAM or Android may terminate the process.

---

# 11. Public Access via Playit.gg (Recommended)

## Create Account

https://playit.gg

## Install Agent in Ubuntu

```
cd ~
wget https://github.com/playit-cloud/playit-agent/releases/latest/download/playit-linux-amd64
chmod +x playit-linux-amd64
./playit-linux-amd64
```

It will display a login URL.
Open it in your browser and link the agent.

## Create Tunnel

* Protocol: Minecraft Java
* Local port: 25565
* Region: nearest available

Players connect using the generated domain.

---

# 12. Alternative: Cloudflare Tunnel

Install cloudflared:

```
wget https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb
apt install ./cloudflared-linux-amd64.deb
```

Authenticate:

```
cloudflared tunnel login
```

Create tunnel to port 25565 following Cloudflare documentation.

---

# 13. Performance Recommendations

* view-distance=6
* simulation-distance=5
* Use Paper or Purpur instead of Vanilla
* Avoid large mob farms
* Avoid heavy redstone machines
* Close other Android apps
* Monitor device temperature

---

# 14. Troubleshooting

## Server Closes Immediately

Check RAM allocation. Reduce Xmx value.

## “Killed” message in terminal

Android terminated the process due to memory pressure.

## Players Cannot Connect

Verify tunnel is running and mapped to port 25565.

## High Ping

Tunnel region or mobile network latency may be the cause.

## Phone Overheating

Lower RAM allocation and reduce view distance.

---

# 15. Suggested Repository Structure

```
android-minecraft-server/
│
├── README.md
├── scripts/
│   ├── start-server.sh
│   ├── start-playit.sh
│
├── configs/
│   ├── server.properties.example
│   ├── paper-global.yml.notes
│
└── docs/
    ├── troubleshooting.md
    ├── performance-tips.md
```

---

# 16. Example Start Script

## scripts/start-server.sh

```
#!/bin/bash
cd ~/minecraft
java -Xms1G -Xmx2G -jar server.jar nogui
```

## scripts/start-playit.sh

```
#!/bin/bash
cd ~
./playit-linux-amd64
```

Make executable:

```
chmod +x scripts/*.sh
```

---

# 17. License

This project documentation may be reused and modified freely.
