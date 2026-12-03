# Project overview

This project demonstrates a controlled SOC workflow for ransomware-like behaviour using Wazuh, Splunk, Sysmon, Suricata, Active Directory, and DFIR-IRIS.

## Scope
The exercise used synthetic files only. It did not execute ransomware malware, cryptographically encrypt files, destroy originals, or exfiltrate data. A harmless invoice text file and a harmless PowerShell script were downloaded and handled separately; the invoice did not launch the script.

## Objectives
- Collect endpoint telemetry with Sysmon and Windows Event Channels.
- Monitor a synthetic document directory with Wazuh FIM.
- Validate custom Wazuh rules for content changes, rapid modification patterns, and PowerShell script-block references.
- Investigate endpoint events in Splunk.
- Demonstrate network visibility with Suricata.
- Document findings, response, evidence, and recovery checks in DFIR-IRIS.
