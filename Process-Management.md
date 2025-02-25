# **🖥️ Ubuntu Process Management**  

Processes are the **programs running** on your Ubuntu system. Managing processes effectively helps **improve performance**, **troubleshoot issues**, and **control resource usage**.  

This guide covers **everything** you need to know about process management in Ubuntu! 🚀  

---

## **1️⃣ Viewing Running Processes**  

To **see active processes**, use these commands:  

| **Command** | **Description** |
|------------|----------------|
| `ps` | Shows active processes in the current session. |
| `ps aux` | Displays all processes running on the system. |
| `top` | Shows real-time process monitoring. |
| `htop` | Interactive and color-coded version of `top`. |
| `pgrep process_name` | Finds processes by name. |

📌 **Example:**  
```sh
ps aux  # View all system processes.
top  # Monitor CPU and memory usage in real-time.
pgrep firefox  # Find all processes related to Firefox.
```

---

## **2️⃣ Monitoring System Resources (`top` and `htop`)**  

🔹 **Using `top` (built-in system monitor)**  
```sh
top
```
- Press `q` to **exit**.  
- Press `k` and enter a **PID** to **kill** a process.  

🔹 **Using `htop` (better alternative to `top`)**  
```sh
htop
```
✅ More **user-friendly**, with **colors** and keyboard shortcuts!  

To install `htop`:  
```sh
sudo apt update && sudo apt install htop
```

---

## **3️⃣ Finding and Filtering Processes (`ps` and `pgrep`)**  

🔹 **Find processes by name:**  
```sh
pgrep process_name
```
🔹 **View details of a specific process:**  
```sh
ps aux | grep process_name
```
🔹 **Find process owned by a user:**  
```sh
ps -u username
```
📌 **Example:**  
```sh
pgrep python  # Find Python processes.
ps aux | grep apache  # Find Apache processes.
```

---

## **4️⃣ Stopping/Killing Processes (`kill` and `pkill`)**  

| **Command** | **Description** |
|------------|----------------|
| `kill PID` | Terminates a process by its **Process ID (PID)**. |
| `kill -9 PID` | Forcefully terminates a process. |
| `pkill process_name` | Kills all processes with a specific name. |
| `killall process_name` | Kills all instances of a program. |

📌 **Example:**  
```sh
kill 1234  # Kill process with PID 1234.
kill -9 5678  # Forcefully kill process with PID 5678.
pkill firefox  # Kill all Firefox processes.
killall apache2  # Kill all Apache processes.
```

---

## **5️⃣ Managing Background and Foreground Processes**  

### **Running a Process in the Background (`&`)**  
To start a program **without blocking the terminal**, use `&`:  
```sh
firefox &
```

### **Pausing a Process (`Ctrl + Z`)**  
Press **`Ctrl + Z`** to pause a running process.  

### **Resuming a Paused Process (`fg` or `bg`)**  
| **Command** | **Description** |
|------------|----------------|
| `fg` | Resumes a process in the **foreground**. |
| `bg` | Resumes a process in the **background**. |

📌 **Example:**  
```sh
sleep 100  # Simulate a long-running task.
Ctrl + Z  # Pause it.
bg  # Resume it in the background.
```

### **Listing Background Jobs (`jobs`)**  
```sh
jobs
```

---

## **6️⃣ Changing Process Priority (`nice` and `renice`)**  

Each process has a **priority level** (**-20** = highest, **19** = lowest).  

🔹 **Start a new process with lower priority:**  
```sh
nice -n 10 command
```
🔹 **Change priority of a running process:**  
```sh
renice -n 5 -p PID
```

📌 **Example:**  
```sh
nice -n 10 ./script.sh  # Start script with lower priority.
renice -n -5 -p 1234  # Increase priority of process 1234.
```

---

## **7️⃣ Viewing Process Hierarchy (`pstree`)**  

To see **parent-child relationships** between processes:  
```sh
pstree -p
```
📌 **Example Output:**  
```
systemd─┬─cron
        ├─sshd───bash───htop
        ├─firefox───Web Content
```

---

## **8️⃣ Running Commands on a Schedule (`cron` and `at`)**  

### **Using `cron` (Repeated Tasks)**  
`cron` runs tasks at **scheduled times**.  

🔹 **Edit crontab:**  
```sh
crontab -e
```
🔹 **Example: Run script every day at midnight**  
```sh
0 0 * * * /path/to/script.sh
```

### **Using `at` (One-time Tasks)**  
🔹 **Schedule a task to run later:**  
```sh
echo "python3 script.py" | at 14:30
```
🔹 **View scheduled tasks:**  
```sh
atq
```

---

## **9️⃣ Finding CPU and Memory Usage (`top` and `free`)**  

🔹 **Check CPU Usage:**  
```sh
top
```

🔹 **Check Memory Usage:**  
```sh
free -h
```

---

## **🔚 Summary**  

✅ **Key Takeaways:**  
- Use `top` or `htop` to **monitor** system processes.  
- Use `ps` and `pgrep` to **find** running processes.  
- Use `kill`, `pkill`, or `killall` to **stop** unwanted processes.  
- Use `jobs`, `fg`, and `bg` to **manage background tasks**.  
- Use `nice` and `renice` to **adjust process priority**.  
- Use `cron` and `at` to **schedule tasks**.  