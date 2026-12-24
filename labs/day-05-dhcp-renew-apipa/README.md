# Day 05 — DHCP Renew & APIPA

| | |
|---|---|
| **Module** | Networking Fundamentals / IT Support |
| **Objective** | Request a fresh DHCP lease and recognise an APIPA address |
| **Environment** | Windows 11, PowerShell 7 (administrator) |
| **Tools** | `ipconfig /renew`, `ipconfig` |

## Concepts

- `ipconfig /renew` asks the DHCP server for a new lease immediately.
- If no DHCP server answers, Windows assigns itself an **APIPA** address
  in `169.254.0.0/16`, with no gateway and no internet access.
- Seeing `169.254.x.x` means: investigate DHCP or the physical link first.

## Evidence

**After renewing, a valid lease was received:**

![IP configuration after renew](./ipconfig-after-renew.png)

## Results

| Item | Value |
|---|---|
| IPv4 address | 192.168.1.4 |
| Subnet mask | 255.255.255.0 (/24) |
| Default gateway | 192.168.1.1 |

The address changed from the earlier lease (192.168.1.2), which proves
DHCP addresses are temporary by design.

## Troubleshooting rule

> `169.254.x.x` = DHCP did not answer. Check the cable, then the DHCP server,
> then run `ipconfig /renew` again.
