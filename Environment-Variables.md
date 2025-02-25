# **🌍 Ubuntu Environment Variables**


## **🔹 1. What Are Environment Variables? (Beginner-Friendly Explanation)**
### **📌 What is an Environment Variable?**
An **environment variable** is a **key-value pair** that stores important system or user information. These variables are used by applications, scripts, and the operating system to configure settings and store paths.

🔹 **Example:** When you type `echo $HOME`, it shows your home directory path.

### **📌 Why Are Environment Variables Important?**
- Store **system paths** (e.g., where programs are installed)
- Define **configuration settings** (e.g., language, default editor)
- Set up **user preferences** (e.g., custom scripts, aliases)
- Manage **application behavior** (e.g., Python, Java, and Node.js environments)

---

# **🔹 2. Viewing Environment Variables**
You can **see all environment variables** currently set on your system using:  
```sh
printenv
```
or  
```sh
env
```
📌 This will show **a long list** of variables like:
```
HOME=/home/lucy
USER=lucy
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
SHELL=/bin/bash
```
### **✅ View a Specific Variable**
To check the value of a specific variable, use `echo`:  
```sh
echo $HOME
```
📌 **Example output:**
```
/home/lucy
```

---

# **🔹 3. Commonly Used Environment Variables**
| **Variable** | **Description** |
|-------------|----------------|
| `$HOME` | Home directory path |
| `$USER` | Current username |
| `$SHELL` | Default shell (e.g., `/bin/bash`) |
| `$PATH` | List of directories where Ubuntu looks for commands |
| `$PWD` | Current working directory |
| `$LANG` | System language |
| `$EDITOR` | Default text editor |
| `$LOGNAME` | Login name of the user |

---

# **🔹 4. Setting Environment Variables Temporarily**
🔹 **Use the `export` command** to set an environment variable **for the current session only**.

### **✅ Example: Setting a New Variable**
```sh
export MY_NAME="Lucy Berry"
```
Now, if you check:  
```sh
echo $MY_NAME
```
📌 **Output:**  
```
Lucy Berry
```

### **✅ Example: Modifying `$PATH`**
If you install a new program and want Ubuntu to recognize it:
```sh
export PATH=$PATH:/home/lucy/my_programs
```
📌 This **adds `/home/lucy/my_programs`** to your `$PATH` so that you can run programs from there.

🔹 **Remember:** Temporary environment variables **disappear when you close the terminal**.

---

# **🔹 5. Setting Environment Variables Permanently**
To make an environment variable **permanent**, add it to a configuration file.

### **✅ Method 1: Using `~/.bashrc` (For a Single User)**
1️⃣ Open the `.bashrc` file in your home directory:  
```sh
nano ~/.bashrc
```
2️⃣ Add your variable at the bottom:  
```sh
export MY_NAME="Lucy Berry"
```
3️⃣ Save and exit (`CTRL + X`, then `Y`, then `Enter`).  
4️⃣ Apply the changes:  
```sh
source ~/.bashrc
```
📌 Now, the variable will be available every time you open a terminal.

### **✅ Method 2: Using `~/.profile` (For a Single User, Works in GUI Apps Too)**
If you want the variable to be available **even in graphical applications**, add it to `~/.profile` instead of `~/.bashrc`.

Steps are the same as above, just edit:
```sh
nano ~/.profile
```

### **✅ Method 3: Using `/etc/environment` (For All Users)**
If you need an environment variable to be available **for all users on the system**, use `/etc/environment`.

1️⃣ Open the file:  
```sh
sudo nano /etc/environment
```
2️⃣ Add your variable on a new line **without `export`**:  
```
MY_NAME="Lucy Berry"
```
3️⃣ Save and exit.  
4️⃣ Apply changes:  
```sh
source /etc/environment
```
📌 This method requires **a reboot** to fully apply.

---

# **🔹 6. Removing Environment Variables**
### **✅ Temporarily Unset a Variable**
```sh
unset MY_NAME
```
Now, if you run:
```sh
echo $MY_NAME
```
📌 **Output:** _(empty)_

### **✅ Remove a Variable from `~/.bashrc`, `~/.profile`, or `/etc/environment`**
Simply **delete the line** containing the variable and run:
```sh
source ~/.bashrc
```
or  
```sh
source ~/.profile
```

---

# **🔹 7. Using Environment Variables in Scripts**
You can use environment variables inside scripts to make them **more flexible**.

### **✅ Example Script**
Create a script called `greeting.sh`:
```sh
#!/bin/bash
echo "Hello, $USER! Your home directory is $HOME."
```
Make it executable:
```sh
chmod +x greeting.sh
```
Run it:
```sh
./greeting.sh
```
📌 **Output:**
```
Hello, lucy! Your home directory is /home/lucy.
```

---

# **🔹 8. Best Practices for Using Environment Variables**
✅ **Use `$HOME` instead of hardcoding directories**  
❌ Bad:
```sh
cd /home/lucy/Documents
```
✅ Good:
```sh
cd $HOME/Documents
```

✅ **Always export variables inside scripts**  
```sh
export MY_APP_PATH="/opt/myapp"
```

✅ **Use `/etc/environment` for system-wide variables**  
✅ **Use `~/.bashrc` for personal variables**  

---

# **🎯 Final Summary**
| **Action** | **Command** |
|------------|------------|
| View all variables | `printenv` or `env` |
| View a specific variable | `echo $VAR_NAME` |
| Set a temporary variable | `export VAR_NAME="value"` |
| Set a permanent variable (user) | Add `export VAR_NAME="value"` to `~/.bashrc` |
| Set a permanent variable (system-wide) | Add `VAR_NAME="value"` to `/etc/environment` |
| Remove a variable (temporary) | `unset VAR_NAME` |
| Remove a variable (permanent) | Delete it from `.bashrc`, `.profile`, or `/etc/environment` |
