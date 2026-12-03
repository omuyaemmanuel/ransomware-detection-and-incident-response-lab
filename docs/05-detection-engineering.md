# Wazuh detection engineering

## Rule 100145 — content/hash modification
Parent rule 550; checks `changed_fields` for `md5`, `sha1`, or `sha256`; level 10; MITRE T1565.001. Validated on confirmed hash and size changes. This avoids treating mtime-only events as content changes.

## Rule 100146 — rapid content modification
Correlates five Rule 100145 matches within 60 seconds; level 12; MITRE T1486. Validated using five synthetic files modified in a controlled loop. This is a behavioural indicator, not proof of encryption.

## Rule 100147 — PowerShell directory reference
Parent rule 91802; matches `win.eventdata.scriptBlockText` containing `Ransomware-Lab`; level 10; MITRE T1059.001. Validated on PowerShell 4104 telemetry. A directory reference alone is not malicious.

Review parent IDs, decoder fields, local rule ID conflicts, false positives, and thresholds before deployment elsewhere.
