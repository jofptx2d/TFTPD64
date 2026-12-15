# TFTPD64

Download latest version from Releases:       
https://github.com/tftpdl/TFTPD64/releases/tag/v4.74

## Introduction

Tftpd64 is a compact, open-source multi-protocol network utility for Windows that bundles a TFTP server, TFTP client, DHCP server and proxy, DNS server, SNTP server, and Syslog server in a single portable executable. It is widely deployed by network engineers, embedded developers, and system administrators who need to move configuration files, firmware images, and boot loaders between hosts over UDP without installing a full server stack. The application runs on IPv4 and IPv6, supports block size negotiation and retransmission tuning, and exposes every service through a tabbed GUI that logs each request in real time.

Typical uses include flashing routers, switches, IP phones, and thin clients; serving PXE and UEFI boot files; backing up device startup configurations; capturing Syslog messages from lab equipment; and supplying DHCP options for staged rollouts. Because the tool needs no installation and keeps its settings in an INI file, it runs from a USB stick or a technician's laptop inside isolated management VLANs.

This documentation covers the practical side of Tftpd64: initial setup, per-service configuration, transfer parameters, access control, and diagnostics. Administrators will learn how to bind services to a specific interface, restrict file system access to a safe root directory, and read the built-in log to identify timeouts and permission errors. The sections assume a working knowledge of TCP/IP and are aimed at users who need a dependable TFTP and DHCP solution on Windows without the overhead of enterprise servers.

Tftpd64 bundles five core network infrastructure services into one tiny native Windows binary. Rather than rolling out heavyweight server roles or spinning up a full Linux VM just to flash a switch or PXE-boot an ISO, you get a working provisioning server on any Windows workstation within seconds.

All settings are stored cleanly in a local `tftpd64.ini` file—leaving zero registry clutter and requiring zero installation.

---

## Five Built-In Network Daemons

| Service Module | Port | Core Capabilities & Engineering Use Cases |
| :--- | :---: | :--- |
| ** TFTP Server & Client** | `UDP 69` | High-throughput file transfers with `RFC 2348` blocksize negotiation (`1468` – `65464` bytes), `windowsize` pipelining, and virtual root isolation. |
| ** DHCP Server** | `UDP 67/68` | Standalone IPv4/IPv6 address allocation with **PXE Boot Options (`66` & `67`)**, MAC address reservations, and UEFI/BIOS bootfile routing. |
| ** Syslog Server** | `UDP 514` | Live network telemetry collector with instant UI message filtering, severity tagging, and automatic disk log rotation (`tftpd64.log`). |
| ** SNTP Time Server** | `UDP 123` | Lightweight network time synchronization for air-gapped switches, IP cameras, VoIP phones, and industrial PLC controllers. |
| ** DNS Forwarder** | `UDP 53` | Local DNS resolution and upstream forwarding for isolated staging labs and embedded hardware testing. |

---

##  Real-World Engineering Workflows

###  Cisco / MikroTik / OpenWrt Firmware Recovery & Backup
1. Place the `.bin` firmware file inside your selected **Current Directory** (e.g., `C:\TFTP-Root\`).
2. Bind Tftpd64 to your Ethernet adapter IP address (e.g., `192.168.1.10`).
3. Execute the transfer directly from the device serial/SSH console:
```text
Switch# copy tftp://192.168.1.10/ios-image.bin flash:
Switch# copy running-config tftp://192.168.1.10/core-switch-backup.cfg
```

###  Zero-Touch PXE Network Booting (BIOS & UEFI)
Configure the **DHCP** tab to boot Windows PE, Clonezilla, or Linux installers directly over Ethernet:
* **IP Pool Start Address:** `192.168.10.50`
* **Size of Pool:** `50`
* **Boot File (`Option 67`):** `pxelinux.0` *(Legacy BIOS)* or `bootx64.efi` / `ipxe.efi` *(UEFI x64)*
* **Def. Router & Mask:** `192.168.10.1` / `255.255.255.0`

###  Unattended 24/7 Windows Service Mode (`tftpd64_svc.exe`)
Run Tftpd64 silently in the background even before user logon for continuous Syslog archiving or always-on PXE labs:
```cmd
:: Install and start background Windows Service (run as Administrator)
tftpd64_svc.exe -install
net start Tftpd64_svc

:: Stop and remove background service cleanly
net stop Tftpd64_svc
tftpd64_svc.exe -uninstall
```

---

##  Quick Troubleshooting & Pro Tips

* ** Firewall Blocking TFTP Timeouts:** Windows Defender Firewall blocks inbound `UDP 69` by default. Allow the binary in an elevated PowerShell window:
  ```powershell
  New-NetFirewallRule -DisplayName "Tftpd64 UDP" -Direction Inbound -Program "C:\Tools\Tftpd64\tftpd64.exe" -Action Allow
  ```
* ** Legacy Router / Strict MTU Compatibility:** If older network gear stalls on large `.bin` images, open **Settings → TFTP**, check **PXE Compatibility**, and set **Max Block Size** to `1468` bytes to eliminate IP packet fragmentation.
* ** Read-Only Security Lock:** Switch **TFTP Security** to **Read Only** when hosting PXE boot images on shared networks to prevent unauthorized file uploads.

---

##  Keywords & Indexed Topics

`Tftpd64` • `Tftpd32` • `TFTP Server Windows 10 11` • `PXE Network Boot Server` • `Cisco Firmware Upgrade TFTP` • `Portable DHCP Server Windows` • `Syslog Collector Windows` • `SNTP Time Server` • `OpenWrt TFTP Recovery` • `UEFI PXE Boot` • `Tftpd64 Service Edition` • `Network Admin Toolkit`
