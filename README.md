# Linux System Administration & Automation for DevOps 🐧⚙️

This project demonstrates practical **Linux system administration and automation skills** required for DevOps roles.
It includes user management, permissions, process monitoring, networking configuration, firewall setup, and advanced shell scripting automation using cron jobs.

Based on implementation steps from the project document: 

---

# 📊 Project Overview

This project covers:

* Linux file system management
* User and group administration
* Process monitoring and control
* Networking and firewall configuration
* Shell scripting automation
* Cron job scheduling
* Resource monitoring alerts
* Bulk user creation automation

---

# 🧠 Skills Demonstrated

| Category           | Skills                            |
| ------------------ | --------------------------------- |
| OS Administration  | Linux CLI, File system management |
| User Management    | useradd, groupadd, permissions    |
| Process Management | ps, top, kill                     |
| Networking         | ping, netstat, ip addr            |
| Security           | firewall configuration (ufw)      |
| Automation         | bash scripting                    |
| Scheduling         | cron jobs                         |
| Monitoring         | CPU, memory, disk alerts          |

---

# 📂 Project Structure

```
linux-devops-automation/
│
├── scripts/
│   ├── backup.sh
│   ├── cleanup.sh
│   ├── rotate_logs.sh
│   ├── resource_monitor.sh
│   ├── bulk_user_add.sh
│
├── outputs/
│   ├── disk_usage.txt
│   ├── process_list.txt
│   ├── cpu_mem_usage.txt
│   ├── ping_results.txt
│   ├── timestamp.txt
│
└── README.md
```

---

# 🧪 Tasks Performed

---

# Task 1 – Basic Linux Commands

### Create directories

```bash
mkdir -p /home/devops/academy/project
cd /home/devops/academy/project
```

### Create files

```bash
touch README.md
echo "DevOps Linux Challenge" > notes.txt
cp notes.txt /home/devops/academy/backup/
```

### Set permissions

```bash
chmod 600 README.md
chmod 644 notes.txt
```

---

# Task 2 – User and Group Management

### Create user

```bash
sudo useradd student1
sudo passwd student1
```

### Create group

```bash
sudo groupadd devops
sudo usermod -aG devops student1
```

### Change directory ownership

```bash
sudo chown :devops /home/devops/academy/project
```

### Check disk usage

```bash
du -h /home > disk_usage.txt
```

---

# Task 3 – Process Management

### List running processes

```bash
ps aux > process_list.txt
```

### Background process script

```bash
#!/bin/bash

while true
do
   date >> timestamp.txt
   sleep 60
done
```

Run in background:

```bash
nohup ./date.sh &
```

### Kill process

```bash
ps aux | grep date.sh
kill -9 PID
```

### CPU and Memory snapshot

```bash
top -n1 > cpu_mem_usage.txt
```

---

# Task 4 – Networking

### Network configuration

```bash
ip addr
```

### Ping test

```bash
ping -c 5 google.com > ping_results.txt
```

### Open ports

```bash
ss -tulnp
```

### Firewall configuration

```bash
sudo apt install ufw
sudo ufw enable

sudo ufw allow 80
sudo ufw allow 443
```

---

# Task 5 – Shell Scripting Automation

---

## Backup Script

```bash
#!/bin/bash

backupDir="/home/devops/academy/backup"
projectDir="/home/devops/academy/project"

if [ -d "$projectDir" ]; then
    echo "project dir exists"
    tar -czf "$backupDir/project.tar.gz" "$projectDir"
else
    echo "project dir does not exist"
fi
```

---

## Cleanup Script (Delete files older than 7 days)

```bash
#!/bin/bash

backupDir="/home/devops/academy/backup"

find "$backupDir" -type f -mtime +7 -exec rm {} \;
```

### Cron Job

```bash
crontab -e
```

Example schedule:

```bash
0 2 * * * /home/devops/academy/cleanup.sh
```

---

## Log Rotation Script

```bash
#!/bin/bash

logFile="timestamp.txt"
logDir="/home/devops/academy/logs"

timestamp=$(date +%Y%m%d_%H%M)

if [ -f "$logFile" ] && [ $(stat -c%s "$logFile") -gt 1048576 ]; then
    mv "$logFile" "$logDir/timestamp_$timestamp.txt"
fi
```

---

## Resource Monitoring Script

```bash
#!/bin/bash

logFile="/home/devops/academy/resource_usage.log"

cpuUsage=$(top -bn1 | grep "Cpu(s)" | awk '{print $2 + $4}')
diskUsage=$(df / | awk 'NR==2 {print $5}' | tr -d '%')

echo "$(date) CPU: $cpuUsage% Disk: $diskUsage%" >> $logFile

if (( $(echo "$cpuUsage > 80" | bc -l) )); then
   echo "High CPU usage" | mail -s "CPU Alert" your@email.com
fi
```

---

## Bulk User Creation Script

```bash
#!/bin/bash

usersFile="user_list.txt"
password="12345678"

for user in $(cat $usersFile)
do
   useradd -m $user
   echo "$user:$password" | chpasswd
done
```

---

# 📈 Learning Outcomes

* Linux administration skills
* Bash scripting automation
* Cron job scheduling
* Log management
* Resource monitoring
* DevOps operational practices

---

# 🚀 How to Run

1. Clone repository
2. Navigate to scripts folder
3. Make scripts executable

```bash
chmod +x *.sh
```

4. Run scripts

```bash
./backup.sh
./cleanup.sh
./resource_monitor.sh
```

---

# 👤 Author

Mohammed Abdul Sohail

GitHub:
https://github.com/SOHAIL62786

---

# 📜 License

For educational and portfolio purposes.
