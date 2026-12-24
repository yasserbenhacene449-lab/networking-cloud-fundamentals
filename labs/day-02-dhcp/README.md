# Day 02: DHCP & Static IP

## Concepts

- **DHCP** gives devices their IP configuration automatically: IP address,
  subnet mask, default gateway and DNS server, for a limited **lease** time.
- User devices use DHCP: easy and no address conflicts.
- **Servers need a static IP address** — their address must never change,
  otherwise services like DNS and Active Directory break.
- *Der Server braucht eine feste IP-Adresse.*
- Security note: a rogue DHCP server can hand out wrong settings and
  intercept traffic (DHCP spoofing).

## Lab

```powershell
ipconfig /all
```

## What I found on my PC

- `DHCP activé: Oui` — my address comes automatically from the router.
- DHCP server and default gateway are the same device: `192.168.1.1`.
- Lease obtained on Thursday, expiring Friday — a 24-hour lease that
  renews automatically.
