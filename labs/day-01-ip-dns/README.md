# Day 01: IP Address & DNS Basics

First lab of my System Admin training: understanding my own network configuration.

## Commands used

```powershell
hostname
ipconfig /all
ping 8.8.8.8
nslookup google.com
```

## What I found

- My PC has a private IPv4 address in the `192.168.1.0/24` home network
  (subnet mask `255.255.255.0`).
- The default gateway `192.168.1.1` is my router — the exit to the internet.
  It also acts as my DNS server.
- `ping 8.8.8.8` succeeded: 4 packets sent, 4 received, 0% loss,
  average round-trip time about 78 ms.
- `nslookup google.com` showed how DNS translates a name into addresses:
  an IPv6 address and the IPv4 address `142.251.209.110`.
  The answer was "non-authoritative", meaning it came from my router's
  DNS cache/forwarder, not directly from Google's authoritative server.

## Key concepts

- **IP address** = the address of a device in a network (sender and receiver).
- **DNS** translates names into IP addresses, like a phone contact list
  translates a name into a number.
- *Der DNS-Server übersetzt Namen in IP-Adressen.*
