# **🛠️ Ubuntu Services and Daemons**
🚀 **Learn how to manage background processes (services and daemons) in Ubuntu like a PRO!**  
💡 **No prior knowledge needed!** Even if you're new to Linux, this tutorial will make it super easy for you!  

---

# **🔹 1. What Are Services and Daemons? (Beginner-Friendly)**
Before we start managing them, let's **understand what services and daemons are**!  

### **📌 What is a Service?**
- A **service** is a program that runs in the background and **performs a specific task** on your computer.  
- Examples:  
  - **Web server** (like Apache) → Handles websites  
  - **Database service** (like MySQL) → Stores data  
  - **SSH service** (like sshd) → Allows remote login  

### **📌 What is a Daemon?**
- A **daemon** is a special type of service that runs **continuously** and waits for tasks.  
- The **name of most daemons ends with “d”** (like `sshd`, `crond`).  
- Examples:  
  - `sshd` → Manages SSH remote connections  
  - `crond` → Runs scheduled tasks automatically  

📌 **Key Difference:** All daemons are services, but not all services are daemons.  

---

# **🔹 2. Checking Services (Are They Running?)**
Before you start working with services, you need to know how to **check their status**.  

### **✅ Check If a Service is Running**
```sh
systemctl status <service-name>
```
📌 **Example:** Check if **SSH service** is running  
```sh
systemctl status ssh
```
✅ **Output (If running):**  
```
● ssh.service - OpenBSD Secure Shell server
   Loaded: loaded (/lib/systemd/system/ssh.service; enabled)
   Active: active (running) since Mon 2025-02-25 12:34:56 UTC; 5h ago
```
✅ **Output (If stopped):**  
```
● ssh.service - OpenBSD Secure Shell server
   Loaded: loaded (/lib/systemd/system/ssh.service; disabled)
   Active: inactive (dead)
```

### **✅ List ALL Running Services**
```sh
systemctl list-units --type=service --state=running
```
✅ This command shows **all services currently running** on your system.  

---

# **🔹 3. Starting, Stopping, and Restarting Services**
Now that you know how to check a service, let’s **start, stop, and restart them**!  

### **✅ Start a Service**
```sh
sudo systemctl start <service-name>
```
📌 **Example:** Start **Apache Web Server**  
```sh
sudo systemctl start apache2
```

### **✅ Stop a Service**
```sh
sudo systemctl stop <service-name>
```
📌 **Example:** Stop **Apache Web Server**  
```sh
sudo systemctl stop apache2
```

### **✅ Restart a Service**
```sh
sudo systemctl restart <service-name>
```
📌 **Example:** Restart **MySQL Database Service**  
```sh
sudo systemctl restart mysql
```

### **✅ Reload a Service (Without Restarting)**
```sh
sudo systemctl reload <service-name>
```
📌 **Example:** Reload **Nginx**  
```sh
sudo systemctl reload nginx
```
**📌 What’s the difference between restart and reload?**
- **Restart** → Stops and starts the service again (useful for major changes).  
- **Reload** → Applies changes without stopping the service (faster and safer).  

---

# **🔹 4. Enabling and Disabling Services at Boot**
You can configure services to **start automatically** when the system boots.  

### **✅ Enable a Service at Boot**
```sh
sudo systemctl enable <service-name>
```
📌 **Example:** Enable **SSH Service**  
```sh
sudo systemctl enable ssh
```
✅ Now, SSH will start automatically when you turn on your computer.  

### **✅ Disable a Service at Boot**
```sh
sudo systemctl disable <service-name>
```
📌 **Example:** Disable **Apache Web Server**  
```sh
sudo systemctl disable apache2
```
✅ Now, Apache **will NOT start automatically** at boot.  

### **✅ Check If a Service is Enabled at Boot**
```sh
systemctl is-enabled <service-name>
```
📌 **Example:** Check if **cron** is enabled  
```sh
systemctl is-enabled cron
```
✅ **Output:**  
- `enabled` → Starts at boot  
- `disabled` → Does not start at boot  

---

# **🔹 5. Managing Services WITHOUT systemctl**
Older Linux systems use `service` instead of `systemctl`.  

### **✅ Start a Service**
```sh
sudo service <service-name> start
```
📌 **Example:**  
```sh
sudo service mysql start
```

### **✅ Stop a Service**
```sh
sudo service <service-name> stop
```

### **✅ Restart a Service**
```sh
sudo service <service-name> restart
```

### **✅ Check Service Status**
```sh
sudo service <service-name> status
```
📌 **Example:**  
```sh
sudo service cron status
```

---

# **🔹 6. Managing Daemons (Advanced)**
### **✅ Find Running Daemons**
```sh
ps aux | grep <daemon-name>
```
📌 **Example:** Find **SSH daemon (sshd)**  
```sh
ps aux | grep sshd
```

### **✅ Kill a Running Daemon**
1️⃣ First, find its **Process ID (PID)**  
```sh
ps aux | grep nginx
```
2️⃣ Then, kill it  
```sh
sudo kill <PID>
```
📌 **Example:**  
```sh
sudo kill 1234  # Replace 1234 with the actual PID
```
📌 **Force kill (if needed):**  
```sh
sudo kill -9 <PID>
```

---

# **🔹 7. Debugging and Troubleshooting Services**
### **✅ View Logs of a Specific Service**
```sh
journalctl -u <service-name>
```
📌 **Example:** View logs for **Apache Web Server**  
```sh
journalctl -u apache2
```

### **✅ View the Last 100 Log Entries**
```sh
journalctl -u <service-name> -n 100
```

### **✅ Monitor Logs in Real-Time**
```sh
journalctl -u <service-name> -f
```
📌 **Example:**  
```sh
journalctl -u ssh -f
```
✅ This helps you **debug issues as they happen!**  

---

# **🎯 Final Summary**
✅ **Key Commands to Remember:**  
| **Action** | **Command** |
|------------|------------|
| Check Service Status | `systemctl status <service>` |
| Start a Service | `sudo systemctl start <service>` |
| Stop a Service | `sudo systemctl stop <service>` |
| Restart a Service | `sudo systemctl restart <service>` |
| Enable a Service | `sudo systemctl enable <service>` |
| Disable a Service | `sudo systemctl disable <service>` |
| View Logs | `journalctl -u <service>` |

