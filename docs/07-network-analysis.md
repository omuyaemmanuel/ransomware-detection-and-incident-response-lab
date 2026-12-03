# Network analysis with Suricata

Suricata 8.0.3 provided network-level visibility. Authenticated LDAP traffic was observed from Kali (`10.10.10.20`) to DC01 (`10.10.10.11:389`), including a successful bind using the test account Grace and a search involving the Domain Admins group. Windows Security Event ID 4624 recorded a network logon from Kali around 14:42:17 UTC; the LDAP exchange was observed around 14:42:21 UTC. This supports a directory discovery/reconnaissance interpretation (T1087.002).

The harmless invoice text was retrieved over HTTP. No Suricata alert directly associated with the three-file processing simulation was confirmed. Do not claim Suricata detected that file-processing activity.
