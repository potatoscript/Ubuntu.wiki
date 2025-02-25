# **💾 Ubuntu Disk Management**  

Managing disks efficiently is crucial for maintaining system performance, storage optimization, and preventing data loss. This guide covers **everything from checking disk usage to partitioning, mounting, formatting, and troubleshooting disks**. 🚀  

---

## **1️⃣ Checking Disk Usage**  

### **📌 Check Disk Space with `df`**  

The `df` command displays **disk space usage** of all mounted file systems.  

#### **Run `df` with human-readable format:**  
```sh
df -h
```
✅ **Example Output:**  
```
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1       100G   20G   80G  20% /
tmpfs            16G     0   16G   0% /dev/shm
/dev/sdb1        50G   10G   40G  20% /mnt/data
```
✅ **Key Metrics:**  
- **Size** – Total size of the filesystem.  
- **Used** – Space currently used.  
- **Avail** – Free space remaining.  
- **Use%** – Percentage of disk space used.  
- **Mounted on** – Location where the filesystem is mounted.  

---

### **📌 Check Folder Size with `du`**  

To find the **size of a specific directory**:  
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

## **2️⃣ Managing Partitions**  

Partitions divide a disk into **separate sections**, each acting as an independent storage unit.  

### **📌 List All Partitions with `lsblk`**  
```sh
lsblk
```
✅ **Example Output:**  
```
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
sda      8:0    0   250G  0 disk
├─sda1   8:1    0   100G  0 part /
├─sda2   8:2    0    50G  0 part /home
└─sda3   8:3    0   100G  0 part /data
```
✅ **Key Metrics:**  
- **NAME** – Disk or partition name.  
- **SIZE** – Total partition size.  
- **TYPE** – `disk` (entire disk) or `part` (partition).  
- **MOUNTPOINT** – Where the partition is mounted.  

---

### **📌 Create a New Partition with `fdisk`**  

#### **1️⃣ Open `fdisk` for the target disk**  
```sh
sudo fdisk /dev/sdb
```

#### **2️⃣ Create a new partition**  
- Type **`n`** (new partition).  
- Choose **`p`** (primary partition).  
- Press **Enter** to accept defaults (or define size).  
- Type **`w`** to write changes and exit.  

#### **3️⃣ Format the new partition**  
```sh
sudo mkfs.ext4 /dev/sdb1
```

#### **4️⃣ Mount the partition**  
```sh
sudo mkdir /mnt/newdisk
sudo mount /dev/sdb1 /mnt/newdisk
```

---

## **3️⃣ Mounting & Unmounting Disks**  

### **📌 Manually Mount a Disk**  
```sh
sudo mount /dev/sdb1 /mnt/data
```
✅ **Now, `/mnt/data` can be accessed like a regular folder.**  

### **📌 Auto-Mount at Boot (Permanent Mounting)**  
1️⃣ **Find UUID of the disk:**  
```sh
blkid
```
✅ **Example Output:**  
```
/dev/sdb1: UUID="a1b2c3d4-e5f6-7890-1123-456789abcdef" TYPE="ext4"
```

2️⃣ **Edit `/etc/fstab` to add an entry:**  
```sh
sudo nano /etc/fstab
```
📌 **Add this line at the end:**  
```
UUID=a1b2c3d4-e5f6-7890-1123-456789abcdef  /mnt/data  ext4  defaults  0  2
```
3️⃣ **Apply changes without rebooting:**  
```sh
sudo mount -a
```

---

### **📌 Unmount a Disk**  
To safely remove a mounted disk:  
```sh
sudo umount /mnt/data
```

📌 **If the device is busy, force unmount:**  
```sh
sudo umount -l /mnt/data
```

---

## **4️⃣ Formatting Disks**  

### **📌 Format a Disk with `mkfs`**  
To format a partition to **ext4**:  
```sh
sudo mkfs.ext4 /dev/sdb1
```
✅ **Other filesystems:**  
| Filesystem | Command |
|------------|---------|
| **EXT4** (Linux default) | `mkfs.ext4 /dev/sdb1` |
| **NTFS** (Windows-compatible) | `mkfs.ntfs /dev/sdb1` |
| **FAT32** (USB drives) | `mkfs.vfat /dev/sdb1` |

---

## **5️⃣ Checking & Repairing Disks**  

### **📌 Check Disk Health with `fsck`**  
```sh
sudo fsck /dev/sdb1
```
✅ **Use `-y` to auto-fix errors:**  
```sh
sudo fsck -y /dev/sdb1
```

---

## **6️⃣ Managing Swap Space**  

Swap acts as **virtual RAM**, helping the system when physical memory is full.  

### **📌 Check Swap Usage**  
```sh
swapon --summary
```
📌 **Example Output:**  
```
Filename                Type        Size    Used    Priority
/dev/sda3              partition   4G      1G      -2
```

### **📌 Create a Swap File**  
1️⃣ **Create a 4GB swap file:**  
```sh
sudo fallocate -l 4G /swapfile
```
2️⃣ **Set permissions:**  
```sh
sudo chmod 600 /swapfile
```
3️⃣ **Format as swap:**  
```sh
sudo mkswap /swapfile
```
4️⃣ **Enable swap:**  
```sh
sudo swapon /swapfile
```
5️⃣ **Make it permanent:**  
Add this to `/etc/fstab`:  
```
/swapfile none swap sw 0 0
```

---

## **🔚 Summary**  

✅ **Key Takeaways:**  
- Use `df -h` and `du -sh` to check disk space.  
- Use `lsblk` and `fdisk` to manage partitions.  
- Use `mkfs` to format disks.  
- Use `mount` and `fstab` to mount disks permanently.  
- Use `fsck` to repair disk errors.  
- Use `swapon` to manage swap memory.  