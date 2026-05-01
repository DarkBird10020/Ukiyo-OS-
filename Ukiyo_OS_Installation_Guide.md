# Ukiyo OS — Complete Installation Procedure Guide

Purpose: Step-by-step record of every command executed in the Debian TTY terminal to build the Ukiyo OS from scratch.  
Hardware: Lenovo IdeaPad Gaming (Intel CPU + NVIDIA GTX 1650)  
Internet: USB tethering via Android phone  
Date: March 2026  

---

## Table of Contents
1. Attempt #1 — Debian Trixie (FAILED)
2. Attempt #2 — Debian Sid (SUCCESSFUL)
3. Phase 1: Debian Minimal Install
4. Phase 2: First Boot — TTY Setup
5. Phase 3: Upgrade to Debian Sid
6. Phase 4: Fix APT Breakage
7. Phase 5: NVIDIA Driver Installation
8. Phase 6: Manual Hyprland Test
9. Phase 7: JaKooLit Hyprland Desktop
10. Phase 8: Black Screen Debugging
11. Phase 9: Timeshift Backup
12. Phase 10: PikaOS Gaming Kernel
13. Phase 11: SDDM Wayland Fix
14. Phase 12: Google Antigravity IDE
15. Phase 13: Gaming Stack

---

## Attempt #1 — Debian Trixie (FAILED)

- dhclient missing
- sudo misconfigured
- NVIDIA drivers missing
- PikaOS packages broke system (libEGL.so.1 error)

⚠️ Lesson: Do NOT mix packages across distributions.

---

## Attempt #2 — Debian Sid (SUCCESSFUL)

### Phase 1: Minimal Install
- No desktop environment
- Only SSH + standard utilities

### Phase 2: TTY Setup
```bash
su -
ip link
ip addr add ...
ip route add default via ...
echo "nameserver 8.8.8.8" > /etc/resolv.conf
apt update
apt install sudo
usermod -aG sudo anant
```

### Phase 3: Upgrade to Sid
```bash
echo "deb http://deb.debian.org/debian sid main contrib non-free non-free-firmware" > /etc/apt/sources.list
apt update
apt install sudo isc-dhcp-client
apt dist-upgrade -y
```

### Phase 4: Fix APT
```bash
wget http://ftp.debian.org/debian/pool/main/a/apt/apt_3.1.16_amd64.deb
dpkg -i apt_3.1.16_amd64.deb
apt update
apt --fix-broken install
```

### Phase 5: NVIDIA Drivers
```bash
sudo apt install nvidia-driver firmware-misc-nonfree nvidia-kernel-dkms nvidia-vaapi-driver nvidia-vulkan-icd
sudo apt install linux-headers-amd64
echo 'options nvidia-drm modeset=1' | sudo tee /etc/modprobe.d/nvidia-drm.conf
sudo update-initramfs -u
nvidia-smi
```

### Phase 6: Hyprland Test
```bash
sudo apt install hyprland kitty waybar wofi mako-notifier
Hyprland
```

### Phase 7: JaKooLit Install
```bash
git clone https://github.com/JaKooLit/Debian-Hyprland.git
cd Debian-Hyprland
chmod +x install.sh
./install.sh
```

### Phase 8: Fix Black Screen
```bash
mv ~/.config/hypr/hyprland.conf ~/.config/hypr/hyprland.conf.bak
curl -o ~/.config/hypr/hyprland.conf https://raw.githubusercontent.com/hyprwm/Hyprland/main/example/hyprland.conf
```

### Phase 9: Backup
```bash
sudo apt install timeshift
sudo timeshift-gtk
```

### Phase 10: PikaOS Kernel
```bash
sudo apt install linux-image-6.8.3-pikaos linux-headers-6.8.3-pikaos
```

### Phase 11: SDDM Fix
```bash
sudo apt install weston
```

### Phase 12: Antigravity IDE
```bash
sudo apt install antigravity
```

### Phase 13: Gaming Stack
```bash
sudo dpkg --add-architecture i386
sudo apt install steam libcurl4:i386
sudo apt install mangohud goverlay
```

---

## Final Verification
```bash
cat /etc/os-release
uname -r
nvidia-smi
echo $XDG_SESSION_TYPE
fastfetch
```
