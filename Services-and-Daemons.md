# **🛠️ Ubuntu Services and Daemons**  

**Services and daemons** are background processes that run continuously on your system, handling essential tasks such as networking, logging, and automation. This guide covers everything from **starting, stopping, and enabling services** to managing system daemons effectively. 🚀  

---

## **1️⃣ Understanding Services and Daemons**  

### **📌 What Are Services?**  
A **service** is a background process that runs automatically to provide functionality like a web server (`apache2`), a database (`mysql`), or an SSH server (`sshd`).  

### **📌 What Are Daemons?**  
A **daemon** is a specific type of service that runs continuously, waiting for specific events or requests. Daemons typically have names ending with `d`, such as:  
- `sshd` → Handles SSH connections.  
- `cron` → Executes scheduled tasks.  
- `systemd` → Manages system processes.  

---

## **2️⃣ Managing Services with `systemctl`**  

### **📌 Check the Status of a Service**  
```sh
systemctl status <service-name>
```
✅ **Example:**  
```sh
systemctl status ssh
```
✅ **Example Output:**  
```
● ssh.service - OpenBSD Secure Shell server
   Loaded: loaded (/lib/systemd/system/ssh.service; enabled; vendor preset: enabled)
   Active: active (running) since Mon 2025-02-25 12:34:56 UTC; 5h ago
```
✅ **Key Information:**  
- `active (running)` → The service is running.  
- `inactive (dead)` → The service is stopped.  
- `failed` → The service has encountered an error.  

---

## **3️⃣ Starting and Stopping Services**  

### **📌 Start a Service**  
```sh
sudo systemctl start <service-name>
```
✅ **Example:**  
```sh
sudo systemctl start apache2
```

### **📌 Stop a Service**  
```sh
sudo systemctl stop <service-name>
```
✅ **Example:**  
```sh
sudo systemctl stop apache2
```

### **📌 Restart a Service**  
```sh
sudo systemctl restart <service-name>
```
✅ **Example:**  
```sh
sudo systemctl restart mysql
```

### **📌 Reload a Service (Without Restarting)**  
Some services can reload their configurations without restarting.  
```sh
sudo systemctl reload <service-name>
```
✅ **Example:**  
```sh
sudo systemctl reload nginx
```

---

## **4️⃣ Enabling and Disabling Services**  

### **📌 Enable a Service at Boot**  
To start a service automatically when the system boots:  
```sh
sudo systemctl enable <service-name>
```
✅ **Example:**  
```sh
sudo systemctl enable ssh
```

### **📌 Disable a Service at Boot**  
To prevent a service from starting automatically:  
```sh
sudo systemctl disable <service-name>
```
✅ **Example:**  
```sh
sudo systemctl disable apache2
```

### **📌 Check If a Service is Enabled at Boot**  
```sh
systemctl is-enabled <service-name>
```
✅ **Example:**  
```sh
systemctl is-enabled cron
```
✅ **Example Output:**  
```
enabled
```

---

## **5️⃣ Listing All Services**  

### **📌 List All Active Services**  
```sh
systemctl list-units --type=service --state=running
```

### **📌 List All Services (Active and Inactive)**  
```sh
systemctl list-units --type=service
```

### **📌 List All Services Installed on the System**  
```sh
systemctl list-unit-files --type=service
```

---

## **6️⃣ Managing Services Without `systemctl`**  

For older systems without `systemd`, use `service` commands:  

### **📌 Start a Service**  
```sh
sudo service <service-name> start
```
✅ **Example:**  
```sh
sudo service mysql start
```

### **📌 Stop a Service**  
```sh
sudo service <service-name> stop
```
✅ **Example:**  
```sh
sudo service mysql stop
```

### **📌 Restart a Service**  
```sh
sudo service <service-name> restart
```
✅ **Example:**  
```sh
sudo service apache2 restart
```

### **📌 Check Service Status**  
```sh
sudo service <service-name> status
```
✅ **Example:**  
```sh
sudo service cron status
```

---

## **7️⃣ Managing Daemons with `ps` and `kill`**  

### **📌 List Running Daemons**  
```sh
ps aux | grep <daemon-name>
```
✅ **Example:**  
```sh
ps aux | grep sshd
```

### **📌 Kill a Running Daemon**  
```sh
sudo kill <PID>
```
✅ **Find the Process ID (PID) and terminate it:**  
```sh
ps aux | grep nginx
sudo kill 1234  # Replace 1234 with the actual PID
```

✅ **Force Kill (if needed):**  
```sh
sudo kill -9 <PID>
```

---

## **8️⃣ Log Files for Troubleshooting**  

### **📌 View Logs of a Specific Service**  
```sh
journalctl -u <service-name>
```
✅ **Example:**  
```sh
journalctl -u apache2
```

### **📌 View the Last 100 Log Entries**  
```sh
journalctl -u <service-name> -n 100
```

### **📌 Monitor Logs in Real-Time**  
```sh
journalctl -u <service-name> -f
```
✅ **Example:**  
```sh
journalctl -u ssh -f
```

---

## **🔚 Summary**  

✅ **Key Takeaways:**  
- Use `systemctl start/stop/restart` to control services.  
- Use `systemctl enable/disable` to manage auto-start at boot.  
- Use `systemctl status` to check service status.  
- Use `journalctl` for debugging service logs.  
- Use `ps aux | grep` and `kill` to manage daemons manually.  