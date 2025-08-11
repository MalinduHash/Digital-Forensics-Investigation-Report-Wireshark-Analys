# Wireshark Malware Traffic Analysis – Forensic Report

## 📌 Project Overview
This project demonstrates the analysis of a pre-captured malicious network traffic file (`.pcap`) using Wireshark, with the goal of identifying the infection source, host details, and possible Indicators of Compromise (IoCs).  
The investigation follows a structured digital forensics methodology and includes evidence screenshots, detailed findings, and security recommendations.

## 🕵️‍♂️ Key Objectives
- Determine the **start date and time** of the malicious traffic.
- Identify the **MAC address**, **IP address**, **hostname**, and **username** of the infected Windows computer.
- Determine the **public IP** and **geolocation** of the infected host.
- Understand **how the infection occurred**.
- List **Indicators of Compromise** and recommend preventive measures.

## 📂 Contents
- `Wireshark_Forensics_Report_Template.docx` – Professional investigation template
- Evidence screenshots from Wireshark
- Detailed written analysis and timeline of events
- Summary of findings and prevention recommendations

## 🔍 Findings (Summary)
- **Infected Host:** `FROGGY-PC-Matthew-Frogman`
- **Infection Vector:** Downloaded malicious binary (`1080646`) from `www.devyatinskiy.ru`
- **Method:** Unencrypted HTTP GET request embedding host details
- **Impact:** Potential remote access, further malware installation, data exfiltration

## 🛠 Tools Used
- **Wireshark** – Network traffic analysis
- **WHOIS & IP Geolocation Tools** – Domain/IP investigation
- **Windows 10** – Analysis environment

## 🛡 Recommendations
1. Block malicious domains via DNS filtering
2. Implement user awareness training
3. Deploy endpoint protection
4. Enable strict network monitoring

## 📜 License
This project is for **educational and research purposes only**. Do not use on live systems without authorization.
