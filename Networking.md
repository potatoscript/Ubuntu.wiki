# **🌐 Ubuntu Networking**  

Networking is a **core** part of any Ubuntu system, allowing you to connect to the internet, communicate with other devices, and troubleshoot network issues. This guide provides a **complete** overview of networking commands and configurations in Ubuntu. 🚀  

---

## **1️⃣ Checking Network Configuration**  

To check your system’s network configuration, use these commands:  

| **Command** | **Description** |
|------------|----------------|
| `ip a` | Shows all network interfaces and IP addresses. |
| `ip r` | Displays the routing table. |
| `ifconfig` | Deprecated, but still used for network details. |
| `hostname -I` | Displays the system’s IP address. |
| `nmcli device show` | Shows details of network interfaces (for NetworkManager). |

📌 **Example:**  
```sh
ip a  # Show all network interfaces and assigned IPs.
hostname -I  # Get the system's current IP address.
```

---

## **2️⃣ Managing Network Interfaces**  

Ubuntu allows managing network interfaces using **ip** and **ifconfig**.  

🔹 **Bring up or down a network interface:**  
```sh
sudo ip link set eth0 up   # Enable interface
sudo ip link set eth0 down # Disable interface
```

🔹 **Assign a static IP address:**  
```sh
sudo ip addr add 192.168.1.100/24 dev eth0
```

🔹 **Remove an assigned IP address:**  
```sh
sudo ip addr del 192.168.1.100/24 dev eth0
```

📌 **Example:**  
```sh
sudo ip link set wlan0 up  # Enable Wi-Fi adapter.
```

---

## **3️⃣ Checking Network Connectivity**  

To test if your system can connect to a network:  

| **Command** | **Description** |
|------------|----------------|
| `ping` | Sends packets to test network connectivity. |
| `traceroute` | Shows the route packets take to a destination. |
| `curl` | Fetches data from URLs (like testing internet access). |
| `wget` | Downloads files from the web. |
| `dig` | Queries DNS information. |

📌 **Example:**  
```sh
ping -c 4 google.com  # Test connection to Google.
traceroute google.com  # Trace the route to Google.
```

---

## **4️⃣ Configuring Network Connections**  

### **Using `nmcli` (NetworkManager CLI)**  
To manage network connections on Ubuntu:  

🔹 **List available connections:**  
```sh
nmcli connection show
```
🔹 **Connect to a Wi-Fi network:**  
```sh
nmcli device wifi connect "Network_Name" password "your_password"
```
🔹 **Show available Wi-Fi networks:**  
```sh
nmcli device wifi list
```
🔹 **Check active connections:**  
```sh
nmcli connection show --active
```

---

## **5️⃣ Managing DNS (Domain Name System)**  

DNS resolves domain names (like `google.com`) into IP addresses.  

🔹 **Check current DNS settings:**  
```sh
cat /etc/resolv.conf
```
🔹 **Change DNS to Google’s public DNS:**  
```sh
sudo nano /etc/resolv.conf
```
Add the following:  
```sh
nameserver 8.8.8.8
nameserver 8.8.4.4
```
🔹 **Flush DNS cache:**  
```sh
sudo systemd-resolve --flush-caches
```

---

## **6️⃣ Checking Open Network Ports**  

🔹 **List open network ports:**  
```sh
ss -tuln
```
🔹 **Find which process is using a port:**  
```sh
sudo lsof -i :80
```

📌 **Example:**  
```sh
ss -tuln  # Show open ports.
sudo lsof -i :443  # Check what's using port 443.
```

---

## **7️⃣ Testing Network Speed**  

To check internet speed:  
```sh
wget --output-document=/dev/null http://speedtest.wdc01.softlayer.com/downloads/test500.zip
```

To check local network speed:  
```sh
iperf -s  # Start server
iperf -c 192.168.1.10  # Test speed to a client
```

---

## **8️⃣ Setting Up SSH (Secure Shell) for Remote Access**  

🔹 **Install SSH server:**  
```sh
sudo apt update
sudo apt install openssh-server
```

🔹 **Start SSH service:**  
```sh
sudo systemctl start ssh
sudo systemctl enable ssh
```

🔹 **Check if SSH is running:**  
```sh
sudo systemctl status ssh
```

🔹 **Connect to a remote server using SSH:**  
```sh
ssh username@remote_server_ip
```

📌 **Example:**  
```sh
ssh lucy@192.168.1.100  # Connect to a local machine.
```

---

## **9️⃣ Configuring a Firewall (UFW - Uncomplicated Firewall)**  

🔹 **Check firewall status:**  
```sh
sudo ufw status
```

🔹 **Enable the firewall:**  
```sh
sudo ufw enable
```

🔹 **Allow SSH through the firewall:**  
```sh
sudo ufw allow ssh
```

🔹 **Block a specific IP address:**  
```sh
sudo ufw deny from 192.168.1.50
```

---

## **🔟 Troubleshooting Network Issues**  

### **1️⃣ Restarting Network Service**  
```sh
sudo systemctl restart NetworkManager
```

### **2️⃣ Checking Logs for Errors**  
```sh
sudo journalctl -u NetworkManager --since today
```

### **3️⃣ Checking IP Routes**  
```sh
ip route show
```

### **4️⃣ Reset Network Configuration**  
```sh
sudo dhclient -r && sudo dhclient
```

---

## **🔚 Summary**  

✅ **Key Takeaways:**  
- Use `ip a` to **check network interfaces**.  
- Use `ping` and `traceroute` to **test network connectivity**.  
- Use `nmcli` for **Wi-Fi and Ethernet management**.  
- Use `ss -tuln` to **check open ports**.  
- Use `ufw` to **manage firewall rules**.  
- Use `systemctl restart NetworkManager` to **restart network services**.  
