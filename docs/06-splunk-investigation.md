# Splunk investigation

Splunk Enterprise 10.4.1 was used to investigate WIN10-PRO01 telemetry. The observed field names were `SysmonEventID` and `PowerShellEventID`.

See `../investigations/splunk-queries.md` for searches. Sysmon Event ID 11 showed generated `.lablocked` copies and the restore note. PowerShell Event ID 4104 showed the controlled script block. Sysmon Event ID 1 provided process context; the relevant process-start record had `ParentImage` and `ParentCommandLine` equal to `-`, so parent attribution was unavailable.

Splunk `_time` was UTC in the observed environment; Windows local time was UTC+1. Preserve timezone labels during timeline correlation.
