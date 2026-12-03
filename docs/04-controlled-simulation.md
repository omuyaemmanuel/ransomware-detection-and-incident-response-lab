# Controlled simulation methodology

The harmless `Invoice_Notice.txt` was downloaded from Kali (`10.10.10.20:8000`) and opened in Notepad. A separate harmless `Invoice_Review.ps1` was independently downloaded and manually executed by the test user. It wrote a timestamped marker under the user's TEMP directory. The invoice did not launch the script.

Three synthetic files were selected under `C:\\Ransomware-Lab\\Documents`: `document_1.txt`, `document_2.txt`, and `document_3.txt`. The test created Base64-encoded copies with `.lablocked` extensions and a `README_RESTORE.txt` note. The originals remained unchanged. Base64 is encoding, not encryption; this was not ransomware execution.

Five additional synthetic files were used to validate the rapid-modification threshold. Temporary test artifacts were removed after validation. Original documents were verified present with expected contents; no backup restoration was required.
