# CM5 VNC Remote Desktop Setup

## Overview

This document outlines the steps taken to configure a Raspberry Pi Compute Module 5 (CM5) — without built-in wireless — to connect to WiFi and be accessible via VNC remote desktop from a separate PC.

---

## Hardware Setup

- **Device:** Raspberry Pi Compute Module 5 (without wireless variant)
- **OS:** Raspberry Pi OS
- **Wireless:** USB WiFi dongle connected to the CM5 IO Board's USB-A port
- **Display:** Monitor connected via HDMI
- **Input:** USB keyboard and mouse (via USB hub to free up ports)

---

## Step 1: Connect to WiFi

1. Plug the USB WiFi dongle into one of the CM5 IO Board's USB-A ports.
2. Use a USB hub if needed to accommodate keyboard, mouse, and dongle simultaneously.
3. Click the **network icon** in the top-right corner of the Raspberry Pi OS taskbar.
4. Select your WiFi network and enter the password.

### Verify the connection

Open a terminal and run:

```bash
ping -c 4 google.com
```

A successful response confirms internet connectivity through the dongle.

---

## Step 2: Get the CM5's IP Address

In the terminal, run:

```bash
hostname -I
```

Note the IP address — you will need it to connect from your PC.

---

## Step 3: Enable VNC via raspi-config

In the terminal, run:

```bash
sudo raspi-config
```

Navigate to:

**Interface Options → VNC → Yes**

Finish and reboot when prompted.

---

## Step 4: Install and Configure TigerVNC Server

### Install TigerVNC

```bash
sudo apt install tigervnc-standalone-server
```

### Set a VNC password

```bash
vncpasswd
```

When prompted:
- Set a **full access password** (allows full control of the desktop).
- When asked for a view-only password, select **No** unless specifically needed.

### Start the VNC server

```bash
vncserver :1
```

---

## Step 5: Connect from Your PC

1. Download and install **TigerVNC Viewer** (free, open source) from [tigervnc.org](https://tigervnc.org).
2. Enter the CM5's IP address followed by `:1` — for example: `192.168.1.50:1`
3. Enter the VNC password set in Step 4.
4. You should now see the CM5 desktop on your PC.

---

## Step 6: Configure VNC to Start Automatically on Boot

By default, the VNC server must be started manually after each reboot. To automate this, create a systemd service.

### Create the service file

```bash
sudo nano /etc/systemd/system/vncserver.service
```

Paste the following contents:

```ini
[Unit]
Description=TigerVNC Server
After=network.target

[Service]
Type=forking
User=pi
ExecStartPre=-/usr/bin/vncserver -kill :1
ExecStart=/usr/bin/vncserver :1
ExecStop=/usr/bin/vncserver -kill :1

[Install]
WantedBy=multi-user.target
```

> **Note:** Replace `pi` with your actual username if different.

Save with **Ctrl+O**, then **Enter**, then exit with **Ctrl+X**.

### Enable and start the service

```bash
sudo systemctl daemon-reload
sudo systemctl enable vncserver
sudo systemctl start vncserver
```

### Reboot to verify

```bash
sudo reboot
```

After rebooting, connect from your PC via TigerVNC. The VNC server should be available immediately without any manual intervention.

---

## Result

- CM5 connects to WiFi automatically via USB dongle on boot.
- TigerVNC server starts automatically on boot.
- Full graphical desktop is accessible remotely from a PC via TigerVNC Viewer.
