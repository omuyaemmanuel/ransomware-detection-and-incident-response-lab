# SOC Investigation Report — DFIR-IRIS Case #3

## Executive summary
An authorized, controlled ransomware-behaviour simulation was performed against synthetic files on WIN10-PRO01. The exercise validated Wazuh FIM and custom detection rules, Splunk endpoint investigation, Suricata network visibility, and DFIR-IRIS case documentation.

No actual ransomware malware was executed. The file-processing test created Base64-encoded copies with a `.lablocked` extension; it did not cryptographically encrypt or overwrite the originals. No exfiltration or actual endpoint compromise was established.

## Environment
- Endpoint: WIN10-PRO01 (`10.10.10.10`)
- Account: `CORP\\grace.adeyemi`
- Domain: `corp.emmysoc.lab`
- Wazuh Manager: `10.10.10.1`
- Ubuntu Monitoring: `10.10.10.2` (Splunk Enterprise 10.4.1; Suricata 8.0.3)
- DC01: `10.10.10.11`
- Kali: `10.10.10.20`
- DFIR-IRIS: Case #3, closed after documentation

## Scenario
The harmless invoice text was downloaded and opened separately from the PowerShell script. The PowerShell script was independently downloaded and manually executed by the test user. It wrote a marker file under the user's TEMP directory.

The controlled file-processing exercise selected three synthetic documents in `C:\\Ransomware-Lab\\Documents`. Base64 copies with `.lablocked` extensions and a restore note were created. Original files remained unchanged.

## Detection results
| Rule | Detection | Result |
|---|---|---|
| 100145 | Actual file content/hash modification | Validated |
| 100146 | Five content modifications within 60 seconds | Validated |
| 100147 | PowerShell 4104 script block references lab directory | Validated |

## Network investigation
Suricata observed authenticated LDAP communication from Kali to DC01, including a successful bind and a search involving the Domain Admins group. Windows Security Event ID 4624 provided corresponding network logon evidence. No Suricata alert directly tied to the controlled three-file processing was confirmed.

## Process investigation
The Sysmon process-start record showed `powershell.exe` under `CORP\\grace.adeyemi`. Parent process fields were unavailable (`-`), so parent attribution could not be established from that record.

## Response and recovery
Temporary simulation artifacts were removed. Original synthetic documents were verified present with expected contents. No backup restoration was necessary. The activity remained within the authorized lab.

## Assessment
**Disposition:** Authorized simulation; no confirmed compromise.

DFIR-IRIS Case #3 recorded the investigation note, assets, timeline, tasks, and evidence records. The case was closed after documentation.
