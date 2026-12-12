---
title: NTP Servers
description: We have a pair of GPS-backed stratum 1 NTP servers available for Olilo customers
category: Advanced
author: FingerlessGloves
lastUpdated: 13/11/2026
---

# Network Time Protocol

We have a pair of GPS-backed stratum 1 NTP servers available for Olilo customers! We can't promise they'll stop you being late, but they will keep your devices on time.

NTP is how your devices keep accurate time and ensure their own clocks don't drift away from the actual time. Correct time matters more than you'd think. Even a few minutes out can cause websites to fail with certificate errors, VPN tunnels to drop, and even two-factor codes on your phone to fail.

In this setup, the stratum 0 references are GPS satellites, which carry atomic clocks for super accurate timekeeping. Our servers receive this time directly via GPS, which makes them stratum 1.

## Servers

| Hostname             | Description                                                 |
| -------------------- | ----------------------------------------------------------- |
| `ntp.as212683.net`   | Pool address (resolves to all NTP servers), **recommended** |
| `ntp-1.as212683.net` | Server 1                                                    |
| `ntp-2.as212683.net` | Server 2                                                    |

## Setting up your device

Pick your router or operating system below. If yours isn't listed, use the pool address (or both servers) in its NTP / time server setting.

### Chrony / NTPd

Add this to your config file, then restart the service:

```
pool ntp.as212683.net iburst
```

### OPNsense

1. Go to **Services → Network Time → General**
2. Add `ntp-1.as212683.net` and `ntp-2.as212683.net` as time servers
3. Click **Save**

### pfSense

1. Go to **Services → NTP → Settings**
2. Add `ntp.as212683.net` and tick **Is a Pool**, or add `ntp-1.as212683.net` and `ntp-2.as212683.net` as separate servers
3. Click **Save**

### UniFi (UCG Fibre, UCG Ultra, UDM etc.)

1. Go to **Settings → System → Advanced → Network Time Protocol**
2. Set it to **Manual**
3. Add `ntp-1.as212683.net` and `ntp-2.as212683.net`
4. Click **Apply**

### MikroTik

In WinBox / WebFig, go to **System → NTP Client**, tick **Enabled** and add both servers. Or from the terminal:

```
/system ntp client set enabled=yes servers=ntp-1.as212683.net,ntp-2.as212683.net
```

### VyOS

```
set service ntp server ntp.as212683.net pool
commit
save
```

## About the hardware

Each NTP server is a Raspberry Pi 5 with an Uputronics u-blox GPS module. The module's PPS (pulse per second) signal is fed straight to the Pi, which gives us very precise timekeeping, far better than GPS time over serial alone. We use only GPS and Galileo satellite constellations.
