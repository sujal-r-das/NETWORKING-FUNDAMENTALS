# SNMP, Syslog and Flow Data

**SNMP** allows monitoring systems to query device information and receive notifications. Prefer SNMPv3 with authentication and privacy over older community-string-based deployments. Restrict management access to trusted systems.

**Syslog** transports event messages from routers, switches, servers and applications to a central collector. Useful fields include timestamp, device, severity and message. Time synchronisation is essential for correlating events.

**Flow records** (for example NetFlow/IPFIX) summarise conversations such as source/destination IP, ports, protocol, byte counts and timing. They are useful for traffic patterns and capacity analysis, but are not the same as a full packet capture.

**Operations mission:** design a monitoring plan for a small office. Choose five signals, where each is collected, who receives alerts and what action follows an alert.
