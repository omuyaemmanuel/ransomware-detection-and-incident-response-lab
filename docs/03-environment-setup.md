# Environment setup

Components: Wazuh Manager 4.14.7 release-candidate build; Ubuntu 24.04.5 LTS; Splunk Enterprise 10.4.1; Suricata 8.0.3; DFIR-IRIS 2.4.29; Windows endpoint with Sysmon; Windows Server 2022 evaluation with AD DS.

Relevant telemetry:
- Sysmon Event ID 1: Process creation.
- Sysmon Event ID 11: File creation.
- PowerShell Operational Event ID 4104: Script Block Logging.
- Windows Security Event ID 4624: Successful logon.

Observed Splunk fields: `SysmonEventID`, `PowerShellEventID`, and `SecurityEventID`. Verify field extractions before reusing searches elsewhere.

Wazuh FIM monitored `C:\\Ransomware-Lab\\Documents` in real time. Metadata-only changes such as mtime alone were not treated as proof of content modification.
