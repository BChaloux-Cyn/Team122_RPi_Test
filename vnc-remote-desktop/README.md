# VNC Remote Desktop — CM5

Connect to the Raspberry Pi Compute Module 5 and view/control its desktop from a host computer using VNC.

---

## Purpose

Establish a graphical virtual desktop session on the CM5 that is accessible over the network from a Windows, macOS, or Linux host. This avoids needing a physical monitor connected to the CM5.

---

## Prerequisites

### Hardware
- Raspberry Pi Compute Module 5 on a carrier board with network access
- Host computer on the same network (or direct Ethernet connection)

### CM5 Software
- Raspberry Pi OS Desktop (64-bit) — **must be the Desktop variant**, not Lite
- SSH enabled (via `raspi-config` or an `ssh` file in `/boot/firmware/`)

### Host Software
- An SSH client (built-in on Windows 10+, macOS, Linux)
- A VNC viewer — recommended: [RealVNC Viewer](https://www.realvnc.com/en/connect/download/viewer/) (free)

---

## Step 1 — Enable VNC on the CM5

Connect to the CM5 via SSH:

```bash
ssh pi@<CM5_IP_ADDRESS>
```

Open the Raspberry Pi configuration tool:

```bash
sudo raspi-config
```

Navigate to: **Interface Options → VNC → Yes**

Reboot if prompted:

```bash
sudo reboot
```

> **Alternative (headless):** If the CM5 has no display attached, VNC may fail to start because there is no framebuffer. See [Step 1b](#step-1b--headless-virtual-display-no-monitor-attached) below.

---

## Step 1b — Headless Virtual Display (No Monitor Attached)

If the CM5 is running without a monitor, you must create a virtual framebuffer so VNC has something to render.

Edit the boot config:

```bash
sudo nano /boot/firmware/config.txt
```

Add or uncomment the following lines:

```ini
# Force a resolution for the virtual display
hdmi_force_hotplug=1
hdmi_group=2
hdmi_mode=82
```

`hdmi_mode=82` sets 1920×1080 @ 60Hz. Save and reboot:

```bash
sudo reboot
```

---

## Step 2 — Find the CM5's IP Address

From the CM5 terminal (or via SSH):

```bash
hostname -I
```

Note the first IP address shown (e.g., `192.168.1.50`).

Alternatively, check your router's DHCP client list, or use:

```bash
nmap -sn 192.168.1.0/24
```

from the host computer (replace with your subnet).

---

## Step 3 — Connect with VNC Viewer

1. Open **RealVNC Viewer** (or your preferred VNC client) on the host computer.
2. Enter the CM5's IP address in the address bar:
   ```
   192.168.1.50:5900
   ```
3. When prompted, enter the CM5 credentials:
   - **Username:** `pi` (or your configured user)
   - **Password:** your user password (or the VNC-specific password set in `raspi-config`)
4. The CM5 desktop should appear in a window on your host computer.

---

## Step 4 — (Optional) SSH Tunnel for Security

If connecting over an untrusted network, tunnel VNC over SSH:

```bash
ssh -L 5900:localhost:5900 pi@<CM5_IP_ADDRESS>
```

Then connect VNC Viewer to `localhost:5900` instead of the CM5's IP directly.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| VNC connection refused | VNC server not running | Re-run `raspi-config` and enable VNC; check `sudo systemctl status vncserver-x11-serviced` |
| Black/grey screen in VNC | No display detected (headless) | Apply the `config.txt` changes in Step 1b |
| Authentication failed | Wrong password | Reset VNC password: `vncpasswd` on the CM5 |
| CM5 not found on network | IP changed or SSH not enabled | Check router DHCP table; re-enable SSH via `raspi-config` |

---

## Notes

- Default VNC port is `5900`. If using a display number (`:1`), the port is `5901`.
- RealVNC is pre-installed on Raspberry Pi OS and integrates tightly with `raspi-config`. Third-party VNC servers (TigerVNC, TightVNC) also work but require manual setup.
- For persistent sessions that survive disconnects, consider using a terminal multiplexer (`tmux`) alongside VNC or look into `x11vnc` for connecting to an existing X session.
