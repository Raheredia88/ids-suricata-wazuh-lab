# IDS Laboratory – Suricata & Wazuh Integration

This repository contains the implementation of a laboratory for an Intrusion Detection System (IDS) using **Suricata**, **Docker**, and **Wazuh (SIEM)**.

## 🎯 Objective
To demonstrate the detection of suspicious and malicious network traffic using Suricata and the integration of IDS alerts into a SIEM platform (Wazuh) for centralized analysis and visualization.

## 🧱 Laboratory Architecture
The laboratory environment is composed of:
- **Attacker container:** Kali Linux
- **Target server:** Nginx
- **IDS engine:** Suricata (offline PCAP analysis)
- **SIEM platform:** Wazuh

All components are deployed using Docker and communicate through a private Docker network.

## ⚙️ Technologies Used
- Docker & Docker Compose
- Suricata IDS
- Emerging Threats Open rules
- Wazuh SIEM
- Nmap
- PCAP traffic analysis

## 🚀 How to Run the Lab
```bash
docker-compose up -d
