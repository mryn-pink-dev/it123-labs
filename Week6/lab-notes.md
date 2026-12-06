**Name:** Maryan D. Lusantas & Yasmin Fermin
**Course, Year & Section:** BSIT - 4A
**Subject:** IT 123 – System Administration and Maintenance

# IT 123 – Week 6 Lab Notes
**Network Configuration and Management (Ubuntu Server / netplan / VirtualBox)**

Quick reference notes for this lab — commands, syntax, and gotchas worth remembering.

---

## Commands I used

| Purpose | Command |
|---|---|
| Show interfaces & IPs | `ip a` |
| Show routing table | `ip route` |
| Show DNS config | `cat /etc/resolv.conf` |
| Show actual upstream DNS | `resolvectl status` |
| Edit netplan | `sudo nano /etc/netplan/<file>.yaml` |
| Apply netplan changes | `sudo netplan apply` |
| Test connectivity | `ping -c 4 <ip or host>` |
| Trace the path | `traceroute <host>` (install first: `sudo apt install traceroute -y`) |
| Test DNS resolution | `nslookup <host>` |
| Show listening ports | `ss -tuln` |
| Find netplan filename | `ls /etc/netplan/` (mine was `50-cloud-init.yaml`, not the guide's `00-installer-config.yaml`) |

---

## Netplan templates

**Static IP:**
```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: no
      addresses:
        - 192.168.1.150/24
      gateway4: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8]
```
⚠️ Space after the dash matters — `- 192.168.1.150/24`, not `-192.168.1.150/24`, or netplan throws "expected sequence."

⚠️ `gateway4` is deprecated (warns to use `routes:` instead) but still works fine.

**DHCP:**
```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
```

**DHCP but with manual DNS override** (needed this when the DHCP-assigned DNS wouldn't resolve anything):
```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
```

---

## VirtualBox network types — what actually matters

| Type | VM ↔ VM | VM ↔ Internet | Notes |
|---|---|---|---|
| NAT (plain) | ❌ | ✅ | each VM isolated from the others |
| Internal Network | ✅ | ❌ | fully cut off from the outside |
| **NAT Network** | ✅ | ✅ | the one to use for multi-VM labs like this |

Also: when cloning a VM, use **Full Clone** and let it regenerate the MAC address — otherwise both VMs can end up with the same MAC and cause weird network issues.

---

## My final setup

- **Server A** — static `192.168.1.150/24`, gateway `192.168.1.1`, DNS `8.8.8.8`
- **Server B** — DHCP, leased `192.168.1.3/24` from the NAT Network, DNS manually overridden to `8.8.8.8` / `8.8.4.4`
- Both on a custom **NatNetwork** with subnet changed from the default `10.0.2.0/24` to `192.168.1.0/24`

---

## Troubleshooting flow that actually helped

1. `ping <IP>` first — if this works, the network itself is fine.
2. `ping <hostname>` next — if this fails but the IP ping worked, it's a **DNS problem**, not connectivity.
3. Check `resolvectl status` to see what DNS server is actually being used.
4. `traceroute` only showing hop 1 (the gateway) then `* * *` afterward is **normal** — a lot of routers don't respond to traceroute probes. Not a failure if ping still works.
