# ⚡ Automated SOC & Incident Response System

## 📌 Overview
This project simulates a real-world Security Operations Center (SOC).
It receives attack events, enriches attacker IP data, logs incidents,
and automatically blocks malicious IP addresses using Windows Firewall.

## 🏗 Architecture
Attacker → n8n Webhook → Geo API → Google Sheets → IF Logic → ngrok → Flask → Windows Firewall

## 🛠 Technologies Used
- n8n
- Flask (Python)
- ngrok
- Google Sheets
- Windows Firewall
- Leaflet.js

## 🔥 Key Features
- Event-driven automation
- Geo-location IP enrichment
- Conditional threat detection
- Automated firewall mitigation
- Real-time attack visualization

## 🌍 Live Demo
[View Portfolio Page](https://YOUR-USERNAME.github.io/soc-automation-portfolio/)