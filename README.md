# Ransomware Detection Engineering & Incident Response Lab

A hands-on SOC portfolio project demonstrating endpoint and network telemetry collection, Wazuh detection engineering, Splunk investigation, controlled ransomware-like file activity, and DFIR-IRIS case management.

> **Safety and scope:** This project used a controlled lab and synthetic files. The file-processing demonstration used Base64 encoding and `.lablocked` copies; it did **not** use ransomware malware, cryptographic encryption, destructive activity, or data exfiltration. The invoice text and PowerShell script were downloaded and handled separately. The invoice did not launch the script.

## Objectives
- Build a segmented Windows/AD lab with centralized monitoring.
- Collect endpoint telemetry using Sysmon and Windows Event Channels.
- Use Wazuh FIM to identify file additions and content changes.
- Engineer and validate custom Wazuh rules.
- Investigate endpoint events in Splunk.
- Use Suricata for network visibility, including authenticated LDAP reconnaissance.
- Document findings, response, evidence, and recovery verification in DFIR-IRIS.

## Lab architecture

| System | Lab address | Role |
|---|---:|---|
| Wazuh server | `10.10.10.1` | Wazuh Manager |
| Ubuntu Monitoring | `10.10.10.2` | Splunk Enterprise 10.4.1; Suricata 8.0.3 |
| WIN10-PRO01 | `10.10.10.10` | Windows endpoint |
| DC01 | `10.10.10.11` | Active Directory Domain Controller |
| Kali Linux | `10.10.10.20` | Controlled testing and HTTP hosting |
| CASE-MANAGEMENT | Existing VM | DFIR-IRIS 2.4.29 |

The lab used VirtualBox Internal Network `RANSOMWARE-LAB` (`10.10.10.0/24`) and domain `corp.emmysoc.lab`.

## Validated Wazuh detections

| Rule | Purpose | Severity | Validation |
|---|---|---:|---|
| `100145` | Detects FIM content/hash changes | 10 | Fired on confirmed hash/size change |
| `100146` | Correlates five content modifications within 60 seconds | 12 | Fired during controlled five-file test |
| `100147` | Detects PowerShell 4104 script blocks referencing the monitored lab directory | 10 | Fired on matching script-block telemetry |

See [the custom rules](detections/wazuh/local_rules.xml). An alert is an investigative lead, not proof of ransomware.

## Investigation highlights
- Authenticated LDAP enumeration from Kali to DC01 was observed in Suricata and correlated with Windows Security logon telemetry.
- The harmless invoice text was retrieved and opened separately from the PowerShell script.
- The script was downloaded and manually executed by the test user.
- The controlled file-processing test created three Base64-encoded `.lablocked` copies and a restore note. Original files remained intact.
- Wazuh FIM recorded new files and content changes. Splunk correlated Sysmon process/file events and PowerShell Script Block Logging.
- A five-file rapid modification test validated Rule `100146`.
- Temporary test artifacts were removed; original synthetic documents were verified.
- DFIR-IRIS Case #3 was documented and closed.

## Repository structure
- `docs/` — project, architecture, setup, simulation, detections, investigation, response, and lessons.
- `detections/wazuh/` — validated custom Wazuh rules.
- `investigations/` — Splunk searches and investigation report.
- `reports/` — final project and case reports.
- `evidence/` — supporting screenshots and evidence index.

## Limitations
- No actual ransomware malware, cryptographic encryption, or exfiltration was performed.
- The invoice did not execute or launch PowerShell.
- No Suricata alert directly associated with the three-file processing simulation was confirmed.
- Parent process attribution was unavailable in the relevant Sysmon process-start record.
- The PowerShell directory-reference rule is lab-specific.
- No automated Wazuh-to-DFIR-IRIS integration is claimed.

## Safe-use disclaimer
All testing was performed in an isolated, authorized lab against synthetic data. Do not run simulations against systems or data without explicit authorization.

## Evidence Gallery

The screenshots below are stored in the repository's `evidence/` directory. They show the recorded lab telemetry and case-management artifacts; they do not imply deployment of real ransomware.

### Wazuh — Custom Detection Rules

![Wazuh Rule 100145 — File Content Modification Detection](evidence/wazuh/Wazuh-Rule-100145%E2%80%93FileContentModificationDetection.png)

![Wazuh Rule 100146 — Rapid File Modification Detection](evidence/wazuh/Rapid-File-Modification-Detection.png)

![Wazuh Rule 100147 — PowerShell Script Block Detection](evidence/wazuh/Wazuh-Rule-100147%E2%80%93PowerShell-Script-Block-Detection.png)

### Splunk — Endpoint Investigation

![Splunk PowerShell Event ID 4104 — Script Block Logging, page 1](evidence/splunk/splunk-powershell-event-id-4104-script-block-logging-page-1.png)

![Splunk PowerShell Event ID 4104 — Script Block Logging, page 2](evidence/splunk/splunk-powershell-event-id-4104-script-block-logging-page-2.png)

![Splunk Sysmon Event ID 1 — Process Creation](evidence/splunk/splunk-sysmon-event-id-1-process-creation.png)

![Splunk Sysmon Event ID 11 — File Creation](evidence/splunk/splunk-sysmon-eventid-11-file-creation.png)

### Suricata — Network Analysis

![Suricata LDAP reconnaissance from Kali Linux to DC01](evidence/suricata/suricata-ldap-reconnaissance-kali-to-dc01.png)

### DFIR-IRIS — Case Management

![DFIR-IRIS Case 3 — Evidence Register](evidence/dfir-iris/dfir-iris-case-3-evidence-register.png)

![DFIR-IRIS Case 3 — Investigation Overview](evidence/dfir-iris/dfir-iris-case-3-investigation-overview.png.png)

![DFIR-IRIS Case 3 — Investigation Timeline](evidence/dfir-iris/dfir-iris-case-3-investigation-timeline.png.png)

## Author
Emmanuel Omuya — [GitHub repository](https://github.com/omuyaemmanuel/ransomware-detection-and-incident-response-lab)
