# Results and lessons

## Results
- Wazuh FIM detected file additions and checksum changes.
- Rule 100145 distinguished content/hash changes from metadata-only changes.
- Rule 100146 correlated five content changes within 60 seconds.
- Rule 100147 detected PowerShell 4104 script blocks referencing the monitored directory.
- Splunk correlated Sysmon and PowerShell telemetry.
- Suricata provided evidence of authenticated LDAP reconnaissance.
- DFIR-IRIS documented and closed Case #3.
- Cleanup and original-file verification were completed.

## Lessons
1. A FIM event is not automatically evidence of data manipulation; inspect changed attributes and hashes.
2. Tune behavioural thresholds against a baseline.
3. Missing parent-process fields limit attribution.
4. Network and endpoint telemetry provide complementary views.
5. An alert is an investigative lead, not a verdict.

## Limitations
No actual ransomware, cryptographic encryption, or exfiltration; no confirmed Suricata alert for file processing; parent process attribution unavailable; PowerShell directory-reference rule is lab-specific.
