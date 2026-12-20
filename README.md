# Nessus 10.12.7 Download for Windows (x64)

![version](https://img.shields.io/badge/version-10.12.7-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4) ![installer](https://img.shields.io/badge/installer-98_MB-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Overview

Nessus is a vulnerability scanner that installs as a Windows service, serves a web console on port 8834, and checks hosts against a continuously updated plugin feed.

<p align="center">
  <a href="https://github.com/nestrail/Nessus/releases/tag/10.12.7" rel="nofollow">
    <img src="https://img.shields.io/badge/DOWNLOAD-Nessus_10.12.7_%C2%B7_98_MB-00C853?style=for-the-badge&logo=windows&logoColor=white" alt="Download Nessus">
  </a>
</p>

| Version | OS | License | Size | SHA-256 |
|---|---|---|---|---|
| 10.12.7 | Windows 10 / 11, Server 2016+ (x64) | Commercial; free Essentials tier | 98 MB | Published in the release assets (`SHA256SUMS.txt`) |

## Key Features

A scan starts with a policy: which ports to probe, which plugin families to enable, whether to log in to the target over SMB or SSH for a credentialed check. The scanner then matches service banners and file versions against the plugin feed and writes a finding list with severity, CVSS score and remediation text. Results live in the local console and can be exported as HTML, PDF, CSV or Nessus XML.

The difference between a port scan and a Nessus scan is the credentialed pass. With local credentials the scanner reads installed patches, registry settings and configuration files, so it reports missing updates and weak settings instead of guessing from a banner. Compliance checks use the same mechanism against CIS, DISA STIG or PCI DSS audit files.

| Part | What it covers |
|---|---|
| Scan policies | Port ranges, plugin families, safe checks, throttle |
| Credentialed checks | Windows via SMB, Linux via SSH |
| Compliance audits | CIS, STIG, PCI DSS templates |
| Reports | HTML, PDF, CSV, Nessus XML |
| Agents | Offline and roaming hosts, managed from the console |
| Feed | Plugins for vulnerabilities, malware and compliance |

Other details that matter in a Windows estate:

- **Service model.** `Tenable Nessus` runs as a service and survives reboots; the console binds to `localhost:8834`.
- **Local users.** Accounts are separate from Windows accounts unless LDAP or SAML is configured.
- **Scan windows.** Schedules and blackout windows keep production traffic predictable.
- **Offline updates.** A feed archive can be fetched elsewhere and loaded with `nessuscli`.
- **API.** REST endpoints under `/nessus6` drive scans and reports from scripts.

## Works with

| | |
|---|---|
| OS | Windows 10, Windows 11, Windows Server 2016 and newer |
| Architecture | x64 |
| CPU | 2 cores minimum, 4 recommended |
| RAM | 4 GB minimum, 8 GB for large scans |
| Disk | 30 GB free for the application and the plugin feed |
| Network | Outbound HTTPS to the plugin update service; inbound 8834 for the console |
| Rights | Administrator during install and for service control |
| Targets | Windows, Linux, network devices, databases, web applications |

## Install

1. Save `Nessus-10.12.7-x64.msi` and run it from an elevated prompt.
2. Accept the licence and finish the wizard. The service starts automatically.
3. Open `localhost:8834` in a browser and accept the certificate warning for the local console.
4. Choose **Nessus Essentials** and request an activation code with an email address, or paste a Professional licence key.
5. Wait for the plugin feed to download, create a user, and run a first **Basic Network Scan** against a lab subnet.

The initial feed download is the slowest part of the install. On a slow link it can take tens of minutes; the console shows progress and refuses to start scans until the feed is ready.

## Silent install

```cmd
msiexec /i Nessus-10.12.7-x64.msi /qn /norestart
```

The service starts after the MSI finishes. To confirm:

```cmd
sc query "Tenable Nessus"
```

For an unattended activation, register the scanner from an elevated prompt:

```cmd
"C:\Program Files\Tenable\Nessus\nessuscli.exe" fetch --register <ACTIVATION_CODE>
"C:\Program Files\Tenable\Nessus\nessuscli.exe" update
```

Replace `<ACTIVATION_CODE>` with the code from the Tenable email. The command is a placeholder, not a key: never commit a real code to a repository.

## Verify the download

```powershell
Get-FileHash .\Nessus-10.12.7-x64.msi -Algorithm SHA256
```

Compare the value with `SHA256SUMS.txt` in the release assets. Tenable also signs the MSI; right-click the file, open **Properties → Digital Signatures**, and check that the signer is Tenable, Inc.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Console does not open on 8834 | Service stopped or port taken | `sc query "Tenable Nessus"`, then check `netstat -ano | findstr 8834` |
| Activation code rejected | Code already used or for another tier | Request a new Essentials code, or check the Professional key |
| Plugin update fails | Proxy or TLS inspection blocks the feed | Set the proxy in `nessusd.conf` or use an offline feed archive |
| Scan stops at 0% | Target unreachable or host firewall drops probes | Test with `Test-NetConnection` on the scan ports |
| Login loop after install | Browser cached the setup page | Clear site data for `localhost:8834` and reload |
| High memory use during a large scan | Too many concurrent hosts | Lower **Max concurrent checks per host** and split the range |

## FAQ

**Is Nessus free?**
There is a free Essentials tier with a device limit and a full plugin feed. Professional and Manager tiers are paid; the console is the same, the limits differ.

**Does it need internet access?**
For the initial feed download, yes. Air-gapped installations use an offline feed archive and a manual `nessuscli update` step.

**Can it scan without credentials?**
Yes, but the result is limited to exposed services and banners. Credentialed scans find missing patches and configuration issues.

**Which port does the console use?**
TCP 8834 over HTTPS. The scanner also needs outbound 443 to reach the update service.

Install the MSI on the scanning host, open the local console, and run a basic scan against a subnet you own.
