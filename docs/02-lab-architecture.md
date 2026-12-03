# Lab architecture

VirtualBox Internal Network: `RANSOMWARE-LAB`, subnet `10.10.10.0/24`; Windows domain `corp.emmysoc.lab`.

| Host | Lab IP | Role |
|---|---:|---|
| Wazuh server | 10.10.10.1 | Wazuh Manager |
| Ubuntu Monitoring | 10.10.10.2 | Splunk Enterprise 10.4.1; Suricata 8.0.3 |
| WIN10-PRO01 | 10.10.10.10 | Monitored Windows endpoint |
| DC01 | 10.10.10.11 | Active Directory Domain Controller |
| Kali Linux | 10.10.10.20 | Controlled testing and HTTP hosting |
| CASE-MANAGEMENT | Existing VM | DFIR-IRIS 2.4.29 |

Sysmon and Windows Event Channels provide endpoint telemetry. Wazuh Agent forwards events and FIM results to Wazuh Manager. Universal Forwarder sends selected Windows telemetry to Splunk. Suricata provides network protocol visibility. Analysts investigate in Wazuh/Splunk and document in DFIR-IRIS. No automated Wazuh-to-IRIS integration is claimed.
