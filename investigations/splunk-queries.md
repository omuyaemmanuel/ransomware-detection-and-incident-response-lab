# Splunk investigation queries

## Generated file activity
```spl
index=main host="WIN10-PRO01" SysmonEventID=11
("document_1.txt.lablocked" OR "document_2.txt.lablocked" OR "document_3.txt.lablocked" OR "README_RESTORE.txt")
| table _time User Image TargetFilename ProcessGuid
| sort _time
```

## PowerShell Script Block Logging
```spl
index=main host="WIN10-PRO01" PowerShellEventID=4104
"Ransomware-Lab"
| table _time PowerShellEventID ScriptBlockText
| sort _time
```

## Process creation
```spl
index=main host="WIN10-PRO01" SysmonEventID=1
ProcessGuid="{c4faafcc-e4ec-6b0e-f82b-000000002600}"
| table _time User Image CommandLine ParentImage ParentCommandLine ProcessGuid
```

The process-start record showed `powershell.exe` under `CORP\\grace.adeyemi`; parent fields were `-`, so parent attribution was unavailable. Splunk `_time` was UTC; Windows local time was UTC+1. Confirm field extractions before reuse.
