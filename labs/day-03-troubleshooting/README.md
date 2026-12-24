# Day 03 — Troubleshooting: Media Disconnected

| | |
|---|---|
| **Module** | Networking Fundamentals / IT Support |
| **Objective** | Diagnose a total loss of connectivity with a structured method |
| **Environment** | Windows 11, PowerShell 7, Ethernet connection |
| **Tools** | `ipconfig`, `ping` |

## Symptoms

- No websites opened.
- `ping 8.8.8.8`: 4 packets sent, 0 received, **100% loss**.

## Evidence

**Adapter status showed the real cause:**

![Media disconnected](./media-disconnected.png)

**After reconnecting, connectivity was restored:**

![Ping restored](./ping-restored.png)

## Diagnosis

`ipconfig` reported **"Média déconnecté"** (media disconnected) for the
Ethernet adapter. The workstation had no physical link, therefore no IP
configuration and no route to the internet. This was not a DNS problem:
DNS cannot fail before the link itself works.

## Resolution

1. Checked the Ethernet cable connection.
2. Reconnected the link.
3. Verified with `ping 8.8.8.8`: 4/4 replies, 0% loss, avg. 61 ms.

## Troubleshooting method

1. **Physical layer first:** cable, link light, adapter status.
2. **IP configuration:** `ipconfig /all`.
3. **Connectivity:** `ping` the gateway, then an internet address.
4. **Name resolution:** `nslookup`.

Test one layer at a time. The first failing layer is where the fault lives.

## Security note

Screenshots were cropped to remove adapter hardware addresses before publishing.
