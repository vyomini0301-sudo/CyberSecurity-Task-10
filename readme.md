# 🔥 Task 10: Firewall Configuration & Testing

## 📌 Overview
This task demonstrates firewall configuration and testing using iptables, a native Linux firewall framework. Due to dependency issues with UFW in Kali Linux, iptables was used as an alternative as permitted by the task guidelines.

---

## 🛠 Tool Used
- iptables (Linux Firewall)
- Operating System: Kali Linux

---

## ⚙ Firewall Rules Configured

### Allow SSH (Port 22)
```bash
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
