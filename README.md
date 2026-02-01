# IDS Laboratory – Suricata + Wazuh

This repository contains a cybersecurity laboratory implementing a **Network Intrusion Detection System (IDS)** using **Suricata**, deployed with **Docker**, and integrated with the **Wazuh SIEM** platform.

## Laboratory Architecture
The environment simulates a controlled network with:
- Attacker container (Kali Linux)
- Web server container (Nginx)
- IDS engine (Suricata)
- SIEM platform (Wazuh)

All services communicate over a private Docker network.

## Detection Workflow
1. Network traffic is generated between attacker and server.
2. Traffic is captured into PCAP files.
3. Suricata analyzes traffic offline using Emerging Threats rules.
4. Alerts are generated in `eve.json`.
5. Wazuh ingests and correlates IDS alerts.

## Technologies Used
- Docker & Docker Compose
- Suricata IDS
- Emerging Threats Open rules
- Wazuh SIEM

## Academic Context
This project was developed as part of a cybersecurity monitoring and threat detection course.

