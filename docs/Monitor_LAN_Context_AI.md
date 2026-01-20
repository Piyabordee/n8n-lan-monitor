# Monitor LAN 1.0 - n8n Workflow Context Documentation

> **Version**: 1.0  
> **Purpose**: Automated Network Infrastructure Monitoring with Telegram Notifications  
> **Integration**: CSV File + Bash Ping Script + Telegram Bot API  
> **Schedule**: Daily at 6:00 AM (Asia/Bangkok)

---

## 📌 Overview

This workflow automates network infrastructure health monitoring:

1. **Schedule Trigger**: Runs daily at 6:00 AM
2. **Read Server List**: Loads IP addresses from CSV file
3. **Build Server Map**: Creates IP-to-server-name mapping
4. **Batch Ping**: Executes bash script to ping all servers
5. **Format Report**: Generates readable status report with emoji indicators
6. **Send Telegram**: Delivers report to configured chat

---

## 🔷 System Architecture

```mermaid
flowchart LR
    A[⏰ Schedule Trigger] --> B[📄 Read CSV]
    B --> C[📂 Extract File]
    C --> D[✏️ Edit Fields]
    D --> E[🔗 Aggregate]
    E --> F[🗺️ Build Server Map]
    F --> G[🖥️ Execute Ping]
    G --> H[📊 Format Report]
    H --> I[✏️ Edit Fields1]
    I --> J[📱 Telegram]
```

---

## 🔷 Workflow Trigger

| Setting | Value |
|---------|-------|
| Trigger Type | Schedule Trigger |
| Interval | Daily |
| Time | 06:00 |
| Timezone | Asia/Bangkok |

---

## 🔷 Node Details

### 1. Schedule Trigger
| Node Name | Type | Purpose |
|-----------|------|---------|
| `Schedule Trigger` | scheduleTrigger | Initiates workflow at 6:00 AM daily |

### 2. File Reading Nodes
| Node Name | Type | Purpose |
|-----------|------|---------|
| `Read/Write Files from Disk` | readWriteFile | Reads CSV file from configured path |
| `Extract from File` | extractFromFile | Parses CSV content into JSON items |

### 3. Data Transformation Nodes
| Node Name | Type | Purpose |
|-----------|------|---------|
| `Edit Fields` | set | Extracts `IP ADDRESS` → `chatInput`, `TYPE SERVER` → `serverName` |
| `Aggregate` | aggregate | Collects all IP and server name data |
| `Code in JavaScript1` | code | **Build Server Map** - Creates IP-to-info mapping object |

### 4. Network Ping Execution
| Node Name | Type | Purpose |
|-----------|------|---------|
| `Execute Command` | executeCommand | Runs bash script to ping all IPs in parallel |

### 5. Report Generation
| Node Name | Type | Purpose |
|-----------|------|---------|
| `Code in JavaScript` | code | **Format Report** - Generates emoji-styled status report |
| `Edit Fields1` | set | Extracts message for Telegram |

### 6. Notification
| Node Name | Type | Purpose |
|-----------|------|---------|
| `Send a text message` | telegram | Sends report to configured Telegram chat |

---

## 🔷 Key Code Blocks

### Build Server Map (Code in JavaScript1)

```javascript
const allItems = $("Extract from File").all();
const filteredIps = [];
const serverMap = {};

for (const item of allItems) {
    const data = item.json;
    const ip = data['IP ADDRESS'];
    const type = (data['TYPE SERVER'] || "Unknown").toString().trim();
    const hostname = (data['HOSTNAME'] || "").toString().trim();

    if (ip && ip !== "192.168.1.100" && ip !== "192.168.1.101") {
        filteredIps.push(ip);
        serverMap[ip] = { name: type, hostname: hostname };
    }
}

return { json: { ips: filteredIps.join(" "), serverMap: serverMap } };
```

**Purpose**: 
- Reads all items from CSV
- Creates a mapping object `{ "192.168.1.1": { name: "Firewall", hostname: "PA-440" } }`
- Filters out excluded IPs
- Joins IPs into space-separated string for bash script

---

### Batch Ping Script (Execute Command)

```bash
IPS="{{ $json.ips }}"
RESULTS=""
for ip in $IPS; do
    ping -c 1 -W 2 $ip >/dev/null 2>&1
    ec=$?
    case "$ec" in
      0) msg="Connected" ;;
      1) msg="Unreachable or Timeout" ;;
      2) msg="General failure" ;;
      68) msg="Unknown host" ;;
      *) msg="Unknown error" ;;
    esac
    RESULTS="$RESULTS{\"ip\":\"$ip\",\"code\":$ec,\"message\":\"$msg\"},"
done
RESULTS="[${RESULTS%,}]"
echo $RESULTS
```

**Purpose**:
- Pings each IP once with 2-second timeout
- Maps exit codes to human-readable messages
- Outputs JSON array of results

---

### Format Report (Code in JavaScript)

```javascript
const MAX_LENGTH = 4000;  // Telegram message limit
let header = "📊 Infrastructure Report (Part {part}):\n";
let partCount = 1;

results.forEach(item => {
    const statusIcon = item.code === 0 ? "✅" : "🔴";
    const info = serverMap[item.ip] || { name: "Unknown", hostname: "" };
    let serverLabel = `[${info.name}]`;
    if (info.hostname) serverLabel += ` ${info.hostname}`;
    
    const line = `${statusIcon} ${serverLabel} ${item.ip}: ${item.message}`;
    // ... pagination logic for messages > 4000 chars
});

// Summary: ปกติ: X | มีปัญหา: Y
```

**Purpose**:
- Formats results with emoji status icons (✅/🔴)
- Shows server type and hostname
- Splits into multiple parts if > 4000 chars
- Adds summary count at the end

---

## 🔷 CSV File Format

| Column | Description | Example |
|--------|-------------|---------|
| `TYPE SERVER` | Server category | `Firewall`, `Server`, `Switch` |
| `IP ADDRESS` | IP to ping | `192.168.1.1` |
| `HOSTNAME` | Optional hostname | `PA-440`, `DC-Primary` |

**Sample CSV:**
```csv
TYPE SERVER,IP ADDRESS,HOSTNAME
Firewall,192.168.1.1,PA-440
Server,192.168.1.10,DC-Primary
Switch,192.168.1.20,Core-SW-01
Router,192.168.1.254,Main-Router
```

---

## 🔷 Sample Output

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

## 🔷 External Integrations

### Telegram Bot API
| Setting | Value |
|---------|-------|
| Credential Type | Telegram API |
| Message Type | Text |
| Chat ID | Configured in node `YOUR_TELEGRAM_CHAT_ID` |

---

## 🔷 Configuration Required

Before using this workflow, configure:

1. **CSV File Path**: Update `fileSelector` in `Read/Write Files from Disk` node
2. **Telegram Chat ID**: Update `chatId` in `Send a text message` node  
3. **Telegram Credential**: Create Telegram Bot API credential in n8n
4. **IP Filter List**: Modify excluded IPs in `Code in JavaScript1` if needed

---

## 🔷 Error Handling

| Scenario | Handling |
|----------|----------|
| CSV File Not Found | Workflow fails at Read node |
| Ping Timeout | Returns "Unreachable or Timeout" |
| Unknown Host | Returns "Unknown host" |
| Message Too Long | Splits into multiple Telegram messages |
| Parse Error | Returns "Error parsing Ping results" |

---

## 📝 Notes for Modifications

- **Add More Servers**: Simply add rows to CSV file
- **Change Schedule**: Modify `triggerAtHour` in Schedule Trigger node
- **Add Email Output**: Fork after Format Report node to also send via SMTP
- **Change Timeout**: Modify `-W 2` in bash script (seconds)
- **Exclude IPs**: Add to filter condition in Build Server Map code

---

## 🔄 Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-01-19 | Initial release with CSV support, batch ping, Telegram notifications |

---

## 🔷 Workflow Settings

| Setting | Value |
|---------|-------|
| Execution Order | v1 |
| Timezone | Asia/Bangkok |
| Caller Policy | workflowsFromSameOwner |

---

*Generated: 2026-01-20*
