# **🖥️ Ubuntu System Monitoring**  

System monitoring is crucial for maintaining performance, troubleshooting issues, and ensuring the stability of your Ubuntu system. This guide covers **detailed step-by-step explanations** of various **system monitoring tools** for CPU, memory, disk, network, and logs. 🚀  

---

## **1️⃣ Monitoring System Resources**  

### **📌 Check System Performance with `top`**  

The `top` command provides a real-time overview of **CPU usage, memory consumption, and running processes**.  

#### **Run `top`**  
```sh
top
```

#### **Key Metrics Displayed in `top`**  
- **PID** – Process ID  
- **USER** – User running the process  
- **%CPU** – CPU usage  
- **%MEM** – Memory usage  
- **TIME+** – Total CPU time used  
- **COMMAND** – Name of the running command  

#### **Interactive Controls in `top`**  
| Key | Action |
|-----|--------|
| `q` | Quit `top` |
| `k` | Kill a process (enter PID) |
| `r` | Change process priority |
| `h` | Show help menu |

---

### **📌 Advanced System Monitoring with `htop` (Better than `top`)**  

`htop` is an improved version of `top`, with **color-coded output and an easier-to-read interface**.  

#### **Install `htop`**  
```sh
sudo apt install htop
```

#### **Run `htop`**  
```sh
htop
```

#### **Key Features of `htop`**  
✅ **Color-coded CPU & memory usage**  
✅ **Scroll through processes**  
✅ **Easier process management (kill, renice)**  

---

## **2️⃣ Checking CPU & Memory Usage**  

### **📌 CPU Usage with `mpstat`**  
```sh
sudo apt install sysstat  # Install sysstat package
mpstat
```

📌 **Example Output:**  
```
CPU  %usr  %nice  %sys  %iowait  %idle
all   12.3   0.0   3.5     0.2     84.0
```
✅ **`%idle`** – The higher, the better (indicates free CPU).  

---

### **📌 Memory Usage with `free`**  

To check RAM usage:  
```sh
free -h
```
✅ **Example Output:**  
```
              total        used        free      shared  buff/cache   available
Mem:          16Gi         5Gi         8Gi         1Gi         3Gi        10Gi
Swap:          4Gi         1Gi         3Gi
```
✅ **Key Metrics:**  
- **Used** – Memory in use.  
- **Free** – Unused memory.  
- **Available** – Memory available for new programs.  

---

## **3️⃣ Disk & Storage Monitoring**  

### **📌 Check Disk Usage with `df`**  

To see **disk space usage** of all mounted file systems:  
```sh
df -h
```
✅ **Example Output:**  
```
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1       100G   20G   80G  20% /
```
✅ **Key Metrics:**  
- **Size** – Total storage size.  
- **Used** – Space currently in use.  
- **Avail** – Free space left.  
- **Mounted on** – Where the disk is mounted.  

---

### **📌 Check Folder Size with `du`**  

To check the **size of a specific directory**:  
```sh
du -sh /path/to/folder
```
📌 **Example:**  
```sh
du -sh ~/Downloads
```

✅ **Example Output:**  
```
2.5G  /home/user/Downloads
```

---

## **4️⃣ Monitoring Running Processes**  

### **📌 View Running Processes with `ps`**  
```sh
ps aux
```
✅ **Example Output:**  
```
USER       PID %CPU %MEM    COMMAND
root      1023  0.5  1.2    /usr/bin/python3 myscript.py
```

#### **List All Processes by a User**  
```sh
ps -u username
```

#### **Kill a Process by PID**  
```sh
kill PID
```

---

## **5️⃣ Network Monitoring**  

### **📌 Check Network Connections with `netstat`**  
```sh
netstat -tulnp
```
✅ **Example Output:**  
```
Proto  Local Address  Foreign Address  State       PID/Program name
tcp    0.0.0.0:22     0.0.0.0:*        LISTEN      1034/sshd
tcp    127.0.0.1:80   0.0.0.0:*        LISTEN      2045/apache2
```

✅ **Key Metrics:**  
- **Proto** – Protocol (TCP/UDP)  
- **Local Address** – Listening IP & Port  
- **Foreign Address** – Remote connection details  
- **State** – Connection status (`LISTEN`, `ESTABLISHED`)  
- **PID/Program name** – Process using the port  

---

### **📌 Check Active Network Interfaces with `ip`**  
```sh
ip a
```
✅ **Example Output:**  
```
1: lo:  mtu 65536
   inet 127.0.0.1/8 scope host lo
2: eth0: mtu 1500
   inet 192.168.1.100/24 scope global eth0
```

✅ **Key Metrics:**  
- **lo** – Localhost interface  
- **eth0** – Main network interface  
- **inet** – Assigned IP address  

---

## **6️⃣ Log Monitoring**  

### **📌 View System Logs with `journalctl`**  

To see logs for all services:  
```sh
journalctl -xe
```

To see logs for a specific service:  
```sh
journalctl -u service_name
```

📌 **Example (Check logs for Apache web server):**  
```sh
journalctl -u apache2
```

---

## **7️⃣ Advanced System Monitoring Tools**  

### **📌 `glances` – All-in-One System Monitor**  

To install **glances**:  
```sh
sudo apt install glances
```
To run it:  
```sh
glances
```

✅ **Glances shows:**  
- CPU & RAM usage  
- Disk I/O  
- Network usage  
- Active processes  

---

## **8️⃣ Automated Monitoring with `uptime`**  

Check system uptime & load:  
```sh
uptime
```
✅ **Example Output:**  
```
10:30:45 up 5 days,  2:14,  2 users,  load average: 0.15, 0.20, 0.12
```

✅ **Key Metrics:**  
- **Up 5 days** – System running for 5 days.  
- **Load average** – CPU load in last **1 min, 5 min, 15 min**.  

---

## **🔚 Summary**  

✅ **Key Takeaways:**  
- Use `top`, `htop`, and `glances` to monitor CPU & memory usage.  
- Use `df -h` and `du -sh` to check disk space.  
- Use `netstat -tulnp` to monitor network connections.  
- Use `journalctl -xe` to check system logs.  
- Use `uptime` to see system load & uptime.  