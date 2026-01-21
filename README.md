# 🖥️ LAN Monitor - Network Infrastructure Monitoring with n8n

[![n8n](https://img.shields.io/badge/n8n-1.x-FF6D5A?logo=n8n&logoColor=white)](https://n8n.io)
[![Telegram](https://img.shields.io/badge/Telegram-Bot%20API-26A5E4?logo=telegram&logoColor=white)](https://core.telegram.org/bots/api)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

> **Automated Network Monitoring System** that pings infrastructure servers and sends daily status reports via Telegram.

> [!IMPORTANT]
> **Development Transparency**: This project utilizes **AI-assisted** code generation for specific **Bash scripts** and **JavaScript** logic. All AI-generated code has been manually reviewed and verified by a human engineer to ensure security, reliability, and code quality.

---

## 📌 Overview

This n8n workflow monitors network infrastructure by:

1. 📄 **Reading** server list from CSV file
2. 🔍 **Pinging** all servers using bash script
3. 📊 **Generating** formatted status report
4. 📱 **Sending** report to Telegram with emoji indicators

### 🎯 Use Case
Daily infrastructure health check for IT operations team - know which servers are up or down before users report issues.

---

## 🏗️ Workflow Architecture

```mermaid
flowchart LR
    A[⏰ Schedule 6:00 AM] --> B[📄 Read CSV]
    B --> C[🔧 Extract IPs]
    C --> D[📝 Build Server Map]
    D --> E[🖥️ Ping All IPs]
    E --> F[📊 Format Report]
    F --> G[📱 Send Telegram]
```

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 📅 **Scheduled Monitoring** | Runs automatically at 6:00 AM daily |
| 🔍 **Batch Ping** | Pings multiple IPs in parallel using bash |
| 🗺️ **Server Mapping** | Maps IPs to server names and hostnames |
| 📊 **Smart Pagination** | Splits long reports into 4000-char chunks |
| ✅❌ **Status Icons** | Visual indicators for up/down servers |
| 📱 **Telegram Alerts** | Instant notifications to your phone |

---

## 📋 Sample Output

```
📊 Infrastructure Report (Part 1):
✅ [Firewall] PA-440 192.168.1.1: Connected
✅ [Server] DC-Primary 192.168.1.10: Connected
🔴 [Switch] Core-SW-01 192.168.1.20: Unreachable or Timeout
✅ [Router] Main-Router 192.168.1.254: Connected
----------------
ปกติ: 3 | มีปัญหา: 1
```

---

## 📁 Project Structure

```
📦 n8n-lan-monitor/
├── 📄 README.md
├── 📄 LICENSE
├── 📁 workflows/
│   └── Monitor LAN.json
├── 📁 docs/
│   └── Monitor_LAN_Context_AI.md
└── 📁 screenshots/
    ├── telegram-output.png
    └── workflow-overview.png
```

---

## 🛠️ Development Approach

> **Transparency Note**: This workflow was developed using an **AI-assisted approach**.

| Component | Developed By |
|-----------|--------------|
| Workflow architecture & design | Me |
| Node connections & logic flow | Me |
| JavaScript code generation | AI-assisted (ChatGPT/Claude) |
| Bash script logic | AI-assisted |
| Testing & debugging | Me |
| Production deployment | Me |

This demonstrates my ability to:
- ✅ Identify automation opportunities
- ✅ Design effective solutions
- ✅ Leverage AI tools productively
- ✅ Deliver working production systems

---

## 📋 Prerequisites

- [ ] **n8n** (self-hosted) with command execution enabled
- [ ] **Linux server** with `ping` command
- [ ] **Telegram Bot** with API token
- [ ] **CSV file** with server list

### CSV Format (IP.csv)
```csv
TYPE SERVER,IP ADDRESS,HOSTNAME
Firewall,192.168.1.1,PA-440
Server,192.168.1.10,DC-Primary
Switch,192.168.1.20,Core-SW-01
```

---

## 🚀 Installation

### Step 1: Import Workflow
```bash
n8n import:workflow --input=workflows/Monitor\ LAN.json
```

### Step 2: Configure Credentials
Create Telegram Bot credential in n8n:
- Bot Token from [@BotFather](https://t.me/botfather)
- Chat ID from [@userinfobot](https://t.me/userinfobot)

### Step 3: Prepare CSV File
Create `/path/to/your/IP.csv` with your server list.

### Step 4: Update Workflow
1. Update CSV file path in "Read/Write Files from Disk" node
2. Update Telegram Chat ID in "Send a text message" node
3. (Optional) Adjust schedule time in "Schedule Trigger" node

---

## ⚙️ Configuration

### Schedule
Default: Daily at 6:00 AM (Asia/Bangkok timezone)

### Telegram Settings
| Setting | Description |
|---------|-------------|
| Chat ID | Your personal or group chat ID |
| Message Format | Text with emoji status icons |

### IP Filtering
You can exclude specific IPs by modifying the JavaScript filter:
```javascript
if (ip && ip !== "192.168.1.100" && ip !== "192.168.1.101") {
    filteredIps.push(ip);
}
```

---

## 🔍 How It Works

### 1. Read Server List
Reads CSV file containing server info (Type, IP, Hostname)

### 2. Build Server Map
Creates a mapping object for quick lookup:
```javascript
serverMap = {
  "192.168.1.1": { name: "Firewall", hostname: "PA-440" },
  "192.168.1.10": { name: "Server", hostname: "DC-Primary" }
}
```

### 3. Batch Ping
Executes bash script to ping all IPs:
```bash
for ip in $IPS; do
    ping -c 1 -W 2 $ip
    # Returns JSON with status code
done
```

### 4. Generate Report
Formats results with:
- ✅ for connected servers
- 🔴 for unreachable servers
- Summary count at the end

---

## 📝 Changelog

### v1.0 (2026-01-19)
- 🎉 Initial release
- ✨ CSV-based server list
- ✨ Batch ping with bash
- ✨ Telegram notifications
- ✨ Server name mapping

---

## 📄 License

MIT License - see [LICENSE](LICENSE) file.

---

## 👤 Author

**Piyabordee Phongam**

- 💼 Role: IT Automation Engineer
- 🌐 GitHub: [@piyabordee](https://github.com/piyabordee)
- 📧 Email: piyabordee.phongam@gmail.com
- 💼 LinkedIn: [Piyabordee Phongam](https://linkedin.com/in/piyabordee)

---

<p align="center">
  Made with ❤️ and n8n
</p>
