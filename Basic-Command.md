# **Basic Ubuntu Commands Guide**  
This section provides a detailed **step-by-step guide** to essential Ubuntu commands. These commands help you **navigate, manage files, and control the system** in Ubuntu. Whether you're a beginner or an advanced user, this guide ensures you understand each command with clear explanations.  

---

## **📂 1️⃣ Navigating the File System**  
These commands help you move around the Ubuntu file system and find where you are.  

| **Command** | **Description** |
|------------|---------------|
| `pwd` | Prints the current working directory (shows where you are in the file system). |
| `ls` | Lists all files and directories in the current folder. |
| `ls -l` | Lists files in a detailed format (permissions, owner, size, modification date). |
| `ls -a` | Lists all files, including hidden ones (files starting with `.`). |
| `cd foldername` | Changes the directory to `foldername`. |
| `cd ..` | Moves up one directory (to the parent folder). |
| `cd -` | Switches back to the previous directory. |
| `cd /` | Moves to the root directory. |
| `cd ~` | Moves to the home directory. |

📌 **Example:**  
```sh
cd Documents
pwd  # Shows you are in /home/yourusername/Documents
cd ..  # Moves back to the previous folder
```

---

## **📁 2️⃣ Managing Files and Directories**  
These commands let you **create, delete, and manage files** in Ubuntu.  

| **Command** | **Description** |
|------------|---------------|
| `mkdir foldername` | Creates a new folder (directory). |
| `rmdir foldername` | Deletes an empty folder. |
| `rm filename` | Deletes a file. |
| `rm -r foldername` | Deletes a folder and all its contents. |
| `touch filename` | Creates an empty file. |
| `cp file1 file2` | Copies `file1` to `file2`. |
| `cp -r folder1 folder2` | Copies a folder and its contents. |
| `mv file1 file2` | Moves (renames) `file1` to `file2`. |

📌 **Example:**  
```sh
mkdir MyFolder
cd MyFolder
touch file1.txt  # Creates an empty text file
mv file1.txt newfile.txt  # Renames the file
```

---

## **📝 3️⃣ Viewing and Editing Files**  
These commands help you **view or edit files** directly from the terminal.  

| **Command** | **Description** |
|------------|---------------|
| `cat filename` | Displays the content of a file. |
| `less filename` | Opens a file for reading (scroll up/down). |
| `nano filename` | Opens a file in the Nano text editor (simple editing). |
| `vim filename` | Opens a file in the Vim text editor (advanced editing). |

📌 **Example:**  
```sh
cat myfile.txt  # Shows the content of myfile.txt
nano myfile.txt  # Opens the file for editing
```
**To save in Nano:** Press `CTRL + X`, then `Y`, and `Enter`.  

---

## **🔎 4️⃣ Searching for Files and Text**  
These commands help you **find files or search for specific text inside files**.  

| **Command** | **Description** |
|------------|---------------|
| `find /path -name filename` | Finds a file by name in the given path. |
| `grep "word" filename` | Searches for "word" inside `filename`. |
| `grep -r "word" foldername` | Searches for "word" in all files inside `foldername`. |

📌 **Example:**  
```sh
find /home -name "document.txt"  # Searches for a file named document.txt in /home
grep "error" logfile.txt  # Finds lines containing "error" in logfile.txt
```

---

## **🔄 5️⃣ Managing Processes**  
These commands help you **check and manage running programs**.  

| **Command** | **Description** |
|------------|---------------|
| `ps` | Shows a list of currently running processes. |
| `top` | Displays real-time system resource usage (press `q` to exit). |
| `kill processID` | Stops a process using its **process ID (PID)**. |
| `pkill processname` | Stops a process by its name. |

📌 **Example:**  
```sh
ps  # Lists running processes
kill 1234  # Kills process with ID 1234
```

---

## **⚙️ 6️⃣ Managing System and Users**  
These commands allow you to **check system info and manage users**.  

| **Command** | **Description** |
|------------|---------------|
| `whoami` | Shows the current user. |
| `id username` | Displays user ID and group ID. |
| `sudo command` | Runs a command as **superuser** (admin mode). |
| `passwd` | Changes your password. |
| `uptime` | Shows how long the system has been running. |
| `df -h` | Shows available disk space. |
| `free -h` | Displays memory (RAM) usage. |

📌 **Example:**  
```sh
whoami  # Shows your username
sudo apt update  # Runs an update as superuser
```

---

## **🌐 7️⃣ Network and Internet Commands**  
These commands help you **manage network connections** and **check internet status**.  

| **Command** | **Description** |
|------------|---------------|
| `ifconfig` | Shows network information (IP address, etc.). |
| `ping website.com` | Checks if a website is reachable. |
| `curl website.com` | Fetches a webpage’s content. |
| `wget URL` | Downloads a file from the internet. |
| `netstat -tulnp` | Shows all open network connections. |

📌 **Example:**  
```sh
ping google.com  # Checks if Google is reachable
wget https://example.com/file.zip  # Downloads file.zip from example.com
```

---

## **🛠️ 8️⃣ Installing and Managing Software**  
These commands allow you to **install, update, and remove software** in Ubuntu.  

| **Command** | **Description** |
|------------|---------------|
| `sudo apt update` | Updates package lists. |
| `sudo apt upgrade` | Upgrades all installed packages. |
| `sudo apt install package-name` | Installs a new package. |
| `sudo apt remove package-name` | Uninstalls a package. |
| `sudo apt autoremove` | Removes unnecessary packages. |

📌 **Example:**  
```sh
sudo apt update  # Updates package lists
sudo apt install vim  # Installs the Vim text editor
```

---

## **🔌 9️⃣ Shutting Down and Restarting Ubuntu**  
These commands help you **shutdown, restart, or log out** of Ubuntu.  

| **Command** | **Description** |
|------------|---------------|
| `shutdown now` | Shuts down the computer immediately. |
| `shutdown -r now` | Restarts the computer. |
| `reboot` | Restarts the computer. |
| `logout` | Logs out of the current session. |

📌 **Example:**  
```sh
shutdown now  # Shuts down the computer immediately
reboot  # Restarts the system
```

---

## Table of Contents
- [System Information](#system-information)
- [User Management](#user-management)
- [File and Directory Commands](#file-and-directory-commands)
- [Permissions](#permissions)
- [Networking](#networking)
- [Package Management](#package-management)
- [Process Management](#process-management)
- [Disk Management](#disk-management)
- [System Services](#system-services)
- [SSH Commands](#ssh-commands)
- [Firewall Management](#firewall-management)
- [Useful Shortcuts](#useful-shortcuts)

## System Information
```bash
uname -a      # Show system information
lsb_release -a # Show Ubuntu version
hostnamectl    # Display hostname and system info
uptime         # Show system uptime
whoami         # Display current user
id             # Show user ID (UID) and group ID (GID)
free -h        # Display memory usage
vmstat         # Show system performance
``` 

## User Management
```bash
who             # Show logged-in users
whoami          # Show current user
id username     # Get user information
groupadd group  # Create a new group
useradd -m user # Add a new user with home directory
passwd user     # Change user password
usermod -aG group user # Add user to a group
deluser user    # Delete a user
``` 

## File and Directory Commands
```bash
ls -l          # List files with details
pwd            # Print current working directory
cd /path       # Change directory
mkdir newdir   # Create new directory
rm file        # Remove file
rm -r folder   # Remove directory and contents
cp source dest # Copy file
mv old new     # Rename or move file
touch file     # Create an empty file
find / -name filename # Search for a file
``` 

## Permissions
```bash
ls -l file      # Show file permissions
chmod 755 file  # Change permissions
chown user file # Change file ownership
chgrp group file # Change group ownership
``` 

## Networking
```bash
ip a              # Show IP addresses
ifconfig          # Show network interfaces (deprecated)
ip r              # Show routing table
ping google.com   # Test connectivity
netstat -tulnp    # Show open ports
ss -tulnp         # Show network connections
curl -I http://example.com # Fetch headers
``` 

## Package Management
```bash
sudo apt update        # Refresh package list
sudo apt upgrade       # Upgrade all packages
sudo apt install pkg   # Install a package
sudo apt remove pkg    # Remove a package
sudo apt autoremove    # Remove unused dependencies
``` 

## Process Management
```bash
ps aux            # Show running processes
top               # Display real-time process info
htop              # Interactive process manager
kill PID          # Terminate process
killall name      # Kill process by name
pkill name        # Kill process by name
``` 

## Disk Management
```bash
df -h             # Show disk usage
lsblk             # List block devices
fdisk -l          # Show disk partitions
mount /dev/sdX /mnt # Mount disk
umount /dev/sdX   # Unmount disk
``` 

## System Services
```bash
systemctl list-units --type=service  # List running services
sudo systemctl start service         # Start service
sudo systemctl stop service          # Stop service
sudo systemctl restart service       # Restart service
sudo systemctl enable service        # Enable service on boot
sudo systemctl disable service       # Disable service on boot
``` 

## SSH Commands
```bash
ssh user@host     # Connect to SSH server
scp file user@host:/path  # Copy file via SSH
rsync -av file user@host:/path  # Sync files via SSH
``` 

## Firewall Management
```bash
sudo ufw status    # Check firewall status
sudo ufw enable    # Enable firewall
sudo ufw disable   # Disable firewall
sudo ufw allow 22  # Allow SSH
sudo ufw deny 80   # Block HTTP
``` 

## Useful Shortcuts
```bash
Ctrl + C  # Stop running command
Ctrl + Z  # Suspend process
Ctrl + D  # Logout of terminal
Ctrl + R  # Reverse search command history
history   # Show command history
