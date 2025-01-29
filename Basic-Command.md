# Ubuntu Cheat Sheet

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
