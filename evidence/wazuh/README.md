# Wazuh Detection Evidence

This folder contains screenshots validating three custom Wazuh detection rules developed and tested in the ransomware-behaviour simulation lab.

1. **Rule 100145 – File Content Modification Detection:** Detects file-integrity events where content hashes change.
2. **Rule 100146 – Rapid File Modification Detection:** Detects five file-content modification events within a 60-second window.
3. **Rule 100147 – PowerShell Script Block Detection:** Detects PowerShell script blocks referencing the monitored ransomware lab directory.

The screenshots provide evidence of the corresponding Wazuh alerts and rule IDs. All testing was conducted in an authorized, controlled lab environment.
