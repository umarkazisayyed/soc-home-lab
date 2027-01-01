# SOC home lab

I built this small lab at home to learn SOC analyst work. I attacked my own Windows machine from Kali and detected it in Splunk. I also analysed a phishing email and wrote an incident report on a training malware capture.

## Setup

| Part | Role | Address |
|---|---|---|
| Main PC (Windows 11) | Runs VirtualBox and Splunk Enterprise | 192.168.56.1 |
| Windows 11 Enterprise evaluation VM | Victim, with Sysmon and Splunk Universal Forwarder | 192.168.56.107 |
| Kali Linux VM | Attacker | 192.168.56.106 |

Logs go from the victim to Splunk on port 9997 over a VirtualBox host-only network.

## Screenshots

Dashboard:

![Dashboard](08-dashboard.png)

The brute force alert firing:

![The brute force alert firing](06-alert-fired.png)

Alert results: attacker address, target and failure count:

![Alert results: attacker address, target and failure count](07-alert-results.png)

Phishing email headers:

![Phishing email headers](09-phishing-headers.png)

Beaconing traffic in Wireshark:

![Beaconing traffic in Wireshark](12-infected-host.png)

## Progress log

1. Created the Windows victim VM in VirtualBox from Microsoft's evaluation ISO.
2. Gave both VMs two network adapters: NAT for internet and host-only for the private lab network.
3. Installed Splunk Enterprise on the main PC and opened port 9997 for receiving.
4. Turned on the built-in Sysmon on the victim.
5. Installed the Universal Forwarder and saw Windows Application logs arrive in Splunk.
6. Added the Sysmon log to the forwarder's `inputs.conf`.
7. Installed the Splunk Add-on for Sysmon and listed process creation events (Event ID 1) with their command line and parent process.

The search from step 7:

```
index=main source="XmlWinEventLog:*Sysmon*" EventCode=1 | table _time Image CommandLine ParentImage
```

8. Opened SMB (port 445) to Kali only and turned on auditing for failed logons.
9. Ran a small password attack from Kali with NetExec (`nxc smb`) using a list of wrong passwords.
10. Found the failed logins in Splunk (Event ID 4625).
11. Saved a scheduled alert that runs every 5 minutes and flags any address with 5 or more failed logins. I repeated the attack and the alert fired with High severity.

The alert search:

```
index=main EventCode=4625 | stats count values(Account_Name) as accounts by Source_Network_Address, host | where count>=5
```

12. Built a dashboard, "SOC Lab Overview", with four panels: failed logins over time, successful logins over time (Event ID 4624), source of failed logins and top 10 processes. The source panel showed the failed logins from Kali (192.168.56.106) apart from one with no network address.

13. Analysed a real phishing sample. See [phishing-analysis.md](phishing-analysis.md).

14. Investigated a malware traffic capture in Wireshark and wrote it up in [incident-report.md](incident-report.md).

## Problems I hit

- The VM failed to boot with "No bootable option or device was found" because I missed the "Press any key" prompt. I mounted the ISO again and pressed a key in time.
- The Windows VM was very slow after installing.
- Sysmon searches came up empty at first. I checked that Sysmon was recording with `Get-WinEvent`, restarted the forwarder (I had been misspelling `SplunkForwarder`) and searched again over All time.

- The first attack timed out because the VM was slow. `--smb-timeout 30` fixed it.
