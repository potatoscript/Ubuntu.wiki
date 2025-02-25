# **👤 Ubuntu User Management**  

Managing users and permissions is **crucial** for maintaining security and organization in Ubuntu. This **step-by-step** guide covers everything you need to **create, modify, delete, and manage users and groups** effectively.  

---

## **🆔 1️⃣ Understanding Users in Ubuntu**  

Ubuntu is a **multi-user operating system**, meaning multiple users can exist on a single system. Each user has:  

| **Component** | **Description** |
|--------------|---------------|
| **Username** | The name used to log in. |
| **User ID (UID)** | A unique number assigned to each user. |
| **Home Directory** | The personal directory where a user's files are stored. |
| **Shell** | The command-line interface assigned to the user. |

📌 **Example:** To check your **current username**  
```sh
whoami  # Shows the current user
```

---

## **👤 2️⃣ Creating and Managing Users**  

### **➕ Adding a New User**  
To create a new user, use:  
```sh
sudo adduser username  
```  
**Steps:**  
1️⃣ You will be prompted to **set a password**.  
2️⃣ Enter **user details** (optional).  
3️⃣ Press **Enter** to complete the process.  

📌 **Example:**  
```sh
sudo adduser lucy
```
🔹 This creates a new user **lucy** with a home directory at `/home/lucy/`.  

---

### **🛠 Managing User Accounts**  

| **Command** | **Description** |
|------------|---------------|
| `passwd username` | Changes a user's password. |
| `usermod -l newname oldname` | Renames a user. |
| `usermod -d /new/home username` | Changes the user’s home directory. |
| `usermod -s /bin/bash username` | Changes the user’s shell. |

📌 **Example:**  
```sh
sudo passwd lucy  # Change password for lucy
sudo usermod -l berry lucy  # Rename user from lucy to berry
```

---

### **❌ Deleting Users**  

| **Command** | **Description** |
|------------|---------------|
| `sudo deluser username` | Deletes a user (keeps their files). |
| `sudo deluser --remove-home username` | Deletes a user and their home directory. |

📌 **Example:**  
```sh
sudo deluser lucy  # Removes lucy but keeps files
sudo deluser --remove-home lucy  # Removes lucy and deletes home directory
```

---

## **👥 3️⃣ Managing User Groups**  

A **group** is a collection of users with similar permissions.  

### **➕ Creating a Group**  
```sh
sudo addgroup groupname
```

📌 **Example:**  
```sh
sudo addgroup developers  # Creates a group named "developers"
```

---

### **👤 Adding Users to Groups**  

| **Command** | **Description** |
|------------|---------------|
| `sudo usermod -aG groupname username` | Adds a user to a group. |
| `sudo gpasswd -d username groupname` | Removes a user from a group. |

📌 **Example:**  
```sh
sudo usermod -aG developers lucy  # Adds lucy to the developers group
```

---

### **📋 Viewing Users and Groups**  

| **Command** | **Description** |
|------------|---------------|
| `cat /etc/passwd` | Lists all users. |
| `cat /etc/group` | Lists all groups. |
| `groups username` | Shows the groups a user belongs to. |

📌 **Example:**  
```sh
groups lucy  # Shows groups assigned to lucy
```

---

## **🔐 4️⃣ Managing User Permissions**  

Every file and folder in Ubuntu has **permissions** for:  
- **Owner** (User)  
- **Group**  
- **Others (Everyone Else)**  

| **Symbol** | **Permission** |
|-----------|---------------|
| `r` | Read |
| `w` | Write |
| `x` | Execute |

### **🛠 Changing Permissions**  
```sh
chmod 764 filename
```
📌 **Example:**  
```sh
chmod 755 script.sh  # Gives read/write/execute to owner, read/execute to group and others
```

### **🛠 Changing Ownership**  
```sh
sudo chown user:group filename
```
📌 **Example:**  
```sh
sudo chown lucy:developers report.txt  # Changes owner to lucy and group to developers
```

---

## **🛑 5️⃣ Switching and Locking Users**  

| **Command** | **Description** |
|------------|---------------|
| `su - username` | Switches to another user. |
| `sudo -i` | Switches to root user. |
| `passwd -l username` | Locks a user account. |
| `passwd -u username` | Unlocks a user account. |

📌 **Example:**  
```sh
su - lucy  # Switch to user lucy
sudo passwd -l lucy  # Lock lucy's account
```

