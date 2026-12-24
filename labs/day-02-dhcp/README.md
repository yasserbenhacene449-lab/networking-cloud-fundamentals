# Day 02 — DHCP & Static IP Addressing

| | |
|---|---|
| **Module** | Networking Fundamentals |
| **Objective** | Determine how a workstation receives its IP configuration and explain when static addressing is required |
| **Environment** | Windows 11, PowerShell 7, home network `192.168.1.0/24` |
| **Tools** | `ipconfig /all` |

## Concepts

- **DHCP** assigns IP configuration automatically: address, subnet mask,
  default gateway and DNS server, for a limited **lease** time.
- User devices use DHCP: simple, centralised, no address conflicts.
- **Servers require a static IP address.** If a DNS or domain controller
  address changed, every client depending on it would break.
- *Der Server braucht eine feste IP-Adresse.*

## Evidence

**DHCP enabled on the workstation:**

![DHCP enabled](./dhcp-enabled.png)

**Lease obtained Thursday, expiring Friday (24-hour lease):**

![DHCP lease](./lease.png)

## Results

- `DHCP activé: Oui` — the workstation address is assigned automatically.
- DHCP server and default gateway are the same device: `192.168.1.1`.
- Lease duration: 24 hours, renewed automatically before expiry.

## Security note

A rogue DHCP server can distribute false gateway/DNS settings and intercept
traffic (**DHCP spoofing**). Managed switches mitigate this with DHCP snooping.

## Lessons learned

Always verify assumptions with evidence: the address looked manual,
but `ipconfig /all` proved it was leased by DHCP.
