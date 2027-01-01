# Incident report: NetSupport Manager RAT traffic

This is a training exercise, "Easy as 123" (2026-02-28), from [malware-traffic-analysis.net](https://www.malware-traffic-analysis.net/training-exercises.html). I analysed the packet capture in Wireshark inside a Kali VM.

## Summary

The SIEM reported NetSupport Manager RAT signatures for traffic with 45.131.214[.]85 on TCP port 443, starting on 28 February 2026 at 19:55 UTC. The capture shows one Windows computer on the network repeatedly contacting that address.

## Affected computer and user

| Item | Value | Where I found it |
|---|---|---|
| IP address | 10.2.28.88 | Traffic to and from the flagged address |
| MAC address | 00:19:d1:b2:4d:ad | Ethernet header |
| Host name | DESKTOP-TEYQ2NR | NBNS registration |
| User account | brolf | Kerberos AS-REQ |
| Full name | Becka Rolf | SAMR QueryUserInfo response (frame 339) |

Domain: easyas123[.]tech. Domain controller: 10.2.28.2.

## What I saw

- 10.2.28.88 sent HTTP POST requests to `hxxp://45.131.214[.]85/fakeurl.htm`.
- The traffic used port 443, which normally carries encrypted HTTPS, but it was plain HTTP.
- After the first exchange, the POSTs repeated about every 60 seconds. This looks like the computer checking in with the attacker's server (beaconing).

## Not determined

I did not work out how the computer was infected or whether any data was taken.

## Recommended actions

1. Disconnect DESKTOP-TEYQ2NR from the network.
2. Block 45.131.214[.]85 at the firewall.
3. Reset the password for brolf from a clean computer.
4. Check the computer for NetSupport files and startup entries, then rebuild it.
5. Search other computers' logs for the same address.

## Filters used

```
ip.addr == 45.131.214.85
nbns && ip.src == 10.2.28.88
kerberos.CNameString && ip.src == 10.2.28.88
samr
```
