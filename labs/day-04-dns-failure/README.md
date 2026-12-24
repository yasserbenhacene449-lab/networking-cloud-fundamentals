# Day 04 — Troubleshooting: DNS Failure

| | |
|---|---|
| **Module** | Networking Fundamentals / IT Support |
| **Objective** | Prove a DNS failure while internet connectivity still works |
| **Environment** | Windows 11, PowerShell 7 |
| **Tools** | `ping`, `nslookup` |

## Scenario

A user reports: "The internet does not work. No website opens."
The task is to find whether the fault is connectivity or name resolution,
without changing the workstation's real settings.

## Method

A non-existent DNS server address (`192.168.1.250`) was queried directly.
This simulates a broken DNS configuration safely.

## Evidence

**Internet connectivity works — `ping 8.8.8.8`, 4/4 replies, 0% loss, avg. 34 ms:**

![Ping works](./ping-works.png)

**Name resolution fails — repeated DNS timeouts:**

![DNS timeout](./dns-timeout.png)

## Diagnosis

- Numbers work, names fail → the fault is **DNS**, not the internet.
- The queried server never answered, so no name could be translated.

## Resolution in production

1. Check the configured DNS server with `ipconfig /all`.
2. Correct it, or test a known server such as `8.8.8.8`.
3. Clear the cache with `ipconfig /flushdns`.
4. Verify with `nslookup` again.

## Key rule

> If an IP address works but a name does not, suspect DNS first.
