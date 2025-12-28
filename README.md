# 🔐 Major Project: Attack, Detect & Secure a Cloud Environment

This project demonstrates a full **cybersecurity lifecycle** on a cloud-based enterprise environment deployed on **Microsoft Azure**.  
Students act as both **Red Team (Attackers)** and **Blue Team (Defenders)** to simulate real-world attacks, detect them using SIEM, and secure the infrastructure.

---

## 🎯 Objectives
- Perform controlled cyber-attacks on a cloud infrastructure  
- Generate and analyze real security logs  
- Detect attacks using **Wazuh SIEM**  
- Identify misconfigurations and Indicators of Compromise (IOCs)  
- Apply system, network, and application hardening  
- Validate security improvements through re-attacks  

---

## 🧱 Environment Overview
- **Cloud Platform:** Microsoft Azure  
- **Resource Group:** `Skygrid-Solutions`  
- **Operating System:** Ubuntu 22.04 LTS  
- **SIEM:** Wazuh  

---

## 🖥️ Virtual Machines

| VM | Role |
|--|--|
| VM-Internal-Server | Identity & File Services |
| VM-Web-Server | Apache Web Server (DMZ) |
| VM-SIEM | Wazuh SIEM & SOC Workstation |

---

## 🔴 Red Team Activities
- Network scanning (Nmap)  
- SSH brute-force attacks (Hydra)  
- Privilege escalation attempts  
- Web attacks and enumeration (Nikto, Gobuster)  

---

## 🔵 Blue Team Activities
- SIEM log analysis and alert review  
- Identification of attack patterns and IOCs  
- System, network, and application hardening  
- Enhanced logging and monitoring  

---

## 🔁 Validation
Attacks were repeated after hardening to demonstrate:
- Reduced attack surface  
- Improved detection  
- Clear differences in logs before and after hardening  

---

## 🛠️ Tools & Technologies
- Nmap, Hydra, Nikto, Gobuster  
- Wazuh SIEM  
- Apache, FreeIPA  
- Linux security and logging tools  

---
