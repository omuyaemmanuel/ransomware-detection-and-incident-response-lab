# Final Project Report — Ransomware Detection Engineering & Incident Response Lab

## Executive summary
This project built and validated a SOC workflow using Wazuh, Splunk, Sysmon, Suricata, Active Directory, and DFIR-IRIS. A controlled file-processing exercise generated observable endpoint events against synthetic documents. Custom Wazuh rules detected content/hash changes, rapid modification patterns, and PowerShell script-block references to the monitored directory.

This was not an actual ransomware infection. No ransomware malware, cryptographic encryption, destructive file replacement, or data exfiltration was performed.

## Detection outcomes
- Rule 100145 detected file content/hash modification and excluded mtime-only changes.
- Rule 100146 correlated five content-modification events within 60 seconds and fired during a controlled test.
- Rule 100147 detected PowerShell 4104 script blocks referencing `C:\\Ransomware-Lab`.

## Investigation outcomes
Splunk correlated Sysmon Event IDs 1 and 11 with PowerShell Event ID 4104. The relevant process-start record did not provide parent-process attribution. Suricata confirmed authenticated LDAP reconnaissance from Kali to DC01. No direct Suricata alert for the file-processing simulation was confirmed.

## Response and recovery
Temporary test artifacts were removed. Original synthetic files were verified intact. No restoration from backup was required. DFIR-IRIS Case #3 documented the case, assets, timeline, tasks, evidence, and closure.

## Conclusion
The lab demonstrates an evidence-based SOC workflow for controlled ransomware-like behaviour: telemetry collection, detection engineering, SIEM investigation, network analysis, incident documentation, and recovery verification.
