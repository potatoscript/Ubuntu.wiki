# **🔐 Ubuntu File Permissions**  

Understanding **file permissions** is essential for **security and system management** in Ubuntu. This **step-by-step** guide covers everything you need to **view, modify, and manage** permissions effectively.  

---

## **1️⃣ Understanding File Permissions in Ubuntu**  

Every file and folder in Ubuntu has **permissions** that control who can **read, write, or execute** them.  

| **Permission** | **Symbol** | **Numeric Value** | **Description** |
|--------------|----------|----------------|----------------|
| **Read** | `r` | 4 | Allows viewing the file's contents. |
| **Write** | `w` | 2 | Allows modifying or deleting the file. |
| **Execute** | `x` | 1 | Allows running the file as a program/script. |

🔹 **Permission Structure:**  
```sh
-rwxr-xr--  1 lucy developers 1234 Feb 25 12:34 file.txt
```
🔹 **Breaking it down:**  
| **Part** | **Meaning** |
|--------|----------|
| `-` | File type (`-` for a file, `d` for a directory). |
| `rwx` | Owner (User) permissions. |
| `r-x` | Group permissions. |
| `r--` | Other (everyone else) permissions. |
| `lucy` | File owner. |
| `developers` | File's group. |
| `1234` | File size in bytes. |
| `Feb 25 12:34` | Last modification date. |
| `file.txt` | File name. |

📌 **Example:** To check permissions of a file  
```sh
ls -l file.txt
```

---

## **2️⃣ Changing File Permissions with `chmod`**  

The `chmod` command is used to modify file permissions.

### **Method 1: Using Numeric Mode**  

| **Permission** | **Command** | **Meaning** |
|--------------|-----------|-----------|
| `777` | `chmod 777 file.txt` | Everyone can read, write, and execute. |
| `755` | `chmod 755 file.txt` | Owner: full access, others: read & execute. |
| `644` | `chmod 644 file.txt` | Owner: read & write, others: read-only. |
| `600` | `chmod 600 file.txt` | Only owner can read & write. |
| `000` | `chmod 000 file.txt` | No one has access. |

📌 **Example:**  
```sh
chmod 755 script.sh  # Grants execute permission to others.
```

### **Method 2: Using Symbolic Mode**  
| **Symbol** | **Meaning** |
|---------|-----------|
| `u` | User (owner). |
| `g` | Group. |
| `o` | Others. |
| `a` | All (user, group, others). |
| `+` | Add permission. |
| `-` | Remove permission. |
| `=` | Set exact permissions. |

📌 **Examples:**  
```sh
chmod u+x script.sh   # Give execute permission to owner.
chmod g-w file.txt   # Remove write permission from group.
chmod o=r file.txt   # Set others to read-only.
chmod a+rw shared.txt  # Give read & write to everyone.
```

---

## **3️⃣ Changing File Ownership with `chown`**  

The `chown` command lets you change the owner of a file.  

| **Command** | **Description** |
|-----------|----------------|
| `sudo chown newuser file.txt` | Change owner to `newuser`. |
| `sudo chown newuser:newgroup file.txt` | Change owner and group. |
| `sudo chown -R newuser folder/` | Change ownership of a folder and all files inside. |

📌 **Example:**  
```sh
sudo chown lucy report.txt  # Change owner to lucy.
sudo chown lucy:developers project/  # Change owner to lucy and group to developers.
```

---

## **4️⃣ Changing Group Ownership with `chgrp`**  

The `chgrp` command changes the group ownership of a file.  

| **Command** | **Description** |
|-----------|----------------|
| `sudo chgrp newgroup file.txt` | Change group ownership. |
| `sudo chgrp -R newgroup folder/` | Change group ownership for all files in a folder. |

📌 **Example:**  
```sh
sudo chgrp developers file.txt  # Assign file.txt to the "developers" group.
```

---

## **5️⃣ Special Permissions: `SUID`, `SGID`, and `Sticky Bit`**  

### **🔴 SUID (Set User ID)**  
- Allows a file to run as the **file owner** (not the user executing it).  
- Commonly used for **system utilities**.  

| **Command** | **Effect** |
|-----------|------------|
| `chmod u+s file.sh` | Enables SUID. |
| `chmod u-s file.sh` | Disables SUID. |

📌 **Example:**  
```sh
chmod u+s /usr/bin/passwd  # Allows users to change their password.
```

---

### **🟠 SGID (Set Group ID)**  
- Any file created in an SGID directory inherits the **group ownership**.  
- Useful for **shared team folders**.  

| **Command** | **Effect** |
|-----------|------------|
| `chmod g+s folder/` | Enables SGID on a directory. |
| `chmod g-s folder/` | Disables SGID. |

📌 **Example:**  
```sh
chmod g+s /var/shared  # Any new file inside "shared" belongs to the same group.
```

---

### **🟡 Sticky Bit**  
- Prevents users from **deleting files** they don’t own in **shared directories**.  

| **Command** | **Effect** |
|-----------|------------|
| `chmod +t folder/` | Enables Sticky Bit. |
| `chmod -t folder/` | Disables Sticky Bit. |

📌 **Example:**  
```sh
chmod +t /tmp  # Ensures only file owners can delete files in /tmp.
```

---

## **6️⃣ Viewing and Modifying Default Permissions (UMASK)**  

The **default permissions** for new files are controlled by **umask**.  

📌 **View Current Umask:**  
```sh
umask
```

| **Umask Value** | **Default File Permissions** |
|--------------|----------------------|
| `0000` | `rwxrwxrwx` (Everyone has full access). |
| `0022` | `rw-r--r--` (Owner can write, others can read). |
| `0077` | `rw-------` (Only owner has access). |

📌 **Change Default Permissions:**  
```sh
umask 027  # Files created with rw-r----- permissions.
```

---

## **7️⃣ Restricting File Access with `ACL` (Access Control List)**  

ACLs allow **fine-grained permission control** beyond the standard `chmod`.  

| **Command** | **Description** |
|-----------|----------------|
| `setfacl -m u:username:rwx file.txt` | Give a specific user access. |
| `setfacl -m g:groupname:r file.txt` | Give a group read access. |
| `getfacl file.txt` | View ACL settings. |

📌 **Example:**  
```sh
setfacl -m u:lucy:rw file.txt  # Lucy gets read & write access.
```

---

## **🎯 Final Thoughts**  

Now you know **everything** about managing **permissions, ownership, and access control** in Ubuntu! 🚀  

✅ **Key Takeaways:**  
🔹 `chmod` modifies permissions.  
🔹 `chown` changes file owners.  
🔹 `chgrp` changes group ownership.  
🔹 `SUID`, `SGID`, and **Sticky Bit** add extra security.  
🔹 `ACL` provides **fine-grained access control**.  
