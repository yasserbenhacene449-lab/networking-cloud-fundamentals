# Day 01 — IP Address & DNS Basics

| | |
|---|---|
| **Module** | Networking Fundamentals |
| **Objective** | Inspect a workstation's IP configuration and verify connectivity and DNS resolution |
| **Environment** | Windows 11, PowerShell 7, home network `192.168.1.0/24` |
| **Tools** | `hostname`, `ipconfig`, `ping`, `nslookup` |

## Steps

```powershell
hostname
ipconfig /all
ping 8.8.8.8
nslookup google.com
```

## Evidence

**Connectivity test — 4/4 replies, 0% packet loss, avg. 78 ms:**

![ping result](./ping.png)

**DNS resolution — `google.com` resolved via the router:**

![nslookup result](./nslookup.png)

## Results

- Workstation holds a private IPv4 address in `192.168.1.0/24`
  (subnet mask `255.255.255.0`).
- Default gateway and DNS server: `192.168.1.1` (router).
- `ping 8.8.8.8`: 4 sent, 4 received, 0% loss, 37–148 ms, TTL 114.
- `nslookup google.com` returned IPv6 and IPv4 (`142.251.209.110`)
  addresses; the answer was non-authoritative (router DNS cache).

## Key concepts

- **IP address** identifies a device in a network (sender and receiver).
- **DNS** translates names into IP addresses.
- **Default gateway** is the exit from the local network to the internet.
- *Der DNS-Server übersetzt Namen in IP-Adressen.*

## Security note

Private IP addresses and generic hostnames are safe to publish.
MAC addresses, public IPs and credentials must never be committed.

## Lessons learned

Troubleshooting order: check local IP configuration first, then gateway,
then internet connectivity (`ping`), then name resolution (`nslookup`).
