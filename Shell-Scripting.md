# **🐧 Ubuntu Shell Scripting**

## **🔹 1. What is Shell Scripting? (Simple Explanation)**
### **📌 What is a Shell Script?**
A **Shell Script** is a **text file** that contains **commands** that the computer can execute automatically. Instead of typing each command manually, you write them in a file and run it like a program.

🔹 **Example:** If you type these commands manually:
```sh
echo "Hello!"
mkdir new_folder
ls
```
You can **save them in a script** and run the script instead!

### **📌 Why Use Shell Scripts?**
- **Automate repetitive tasks** (e.g., backup files, install software)
- **Save time** (one script instead of typing multiple commands)
- **Run multiple commands at once** without mistakes
- **Schedule tasks** to run automatically (cron jobs)
- **Customize the system** (change settings, manage files)

---

# **🔹 2. Creating and Running a Shell Script**
### **✅ Step 1: Create a New Shell Script**
1️⃣ Open your terminal (`CTRL + ALT + T`).  
2️⃣ Create a new script file using `nano`:
```sh
nano myscript.sh
```
3️⃣ Type this inside the file:
```sh
#!/bin/bash
echo "Hello, world! This is my first shell script."
```
4️⃣ Save the file (`CTRL + X`, then `Y`, then `Enter`).

### **✅ Step 2: Make the Script Executable**
Before running the script, you need to **give it permission** to execute:
```sh
chmod +x myscript.sh
```

### **✅ Step 3: Run the Script**
Now, run the script using:
```sh
./myscript.sh
```
📌 **Output:**
```
Hello, world! This is my first shell script.
```

---

# **🔹 3. Adding Comments to Scripts**
🔹 **Always add comments** to explain your code!  
Use `#` for comments:
```sh
#!/bin/bash
# This script prints a greeting
echo "Hello, world!"
```

---

# **🔹 4. Using Variables in Shell Scripts**
Variables store **data** in a script.

### **✅ Example: Storing a Name**
```sh
#!/bin/bash
NAME="Lucy"
echo "Hello, $NAME!"
```
📌 **Output:**
```
Hello, Lucy!
```

---

# **🔹 5. Taking User Input**
You can **ask the user** for input using `read`:
```sh
#!/bin/bash
echo "Enter your name:"
read USERNAME
echo "Hello, $USERNAME!"
```
📌 **Example Run:**
```
Enter your name:
Lucy
Hello, Lucy!
```

---

# **🔹 6. Conditional Statements (if-else)**
### **✅ Example: Check if a Number is Positive or Negative**
```sh
#!/bin/bash
echo "Enter a number:"
read num

if [ $num -gt 0 ]; then
    echo "The number is positive."
elif [ $num -lt 0 ]; then
    echo "The number is negative."
else
    echo "The number is zero."
fi
```
📌 **Example Run:**
```
Enter a number:
-5
The number is negative.
```

---

# **🔹 7. Loops in Shell Scripting**
### **✅ Example: For Loop**
```sh
#!/bin/bash
for i in 1 2 3 4 5
do
    echo "Number: $i"
done
```
📌 **Output:**
```
Number: 1
Number: 2
Number: 3
Number: 4
Number: 5
```

### **✅ Example: While Loop**
```sh
#!/bin/bash
count=1
while [ $count -le 5 ]
do
    echo "Count: $count"
    count=$((count + 1))
done
```

---

# **🔹 8. Functions in Shell Scripting**
Functions allow you to **reuse code**.

### **✅ Example: Function that Greets the User**
```sh
#!/bin/bash
greet() {
    echo "Hello, $1! Welcome to Ubuntu."
}
greet "Lucy"
```
📌 **Output:**
```
Hello, Lucy! Welcome to Ubuntu.
```

---

# **🔹 9. Working with Files and Directories**
### **✅ Example: Create a Backup Script**
```sh
#!/bin/bash
echo "Creating a backup..."
cp -r ~/Documents ~/Backup
echo "Backup completed!"
```

---

# **🔹 10. Scheduling Shell Scripts (Cron Jobs)**
You can use **cron jobs** to run scripts automatically at specific times.

### **✅ Example: Run a Script Every Day at 8 AM**
1️⃣ Open the cron job editor:
```sh
crontab -e
```
2️⃣ Add this line:
```
0 8 * * * /home/lucy/myscript.sh
```
📌 Now, `myscript.sh` will run **every day at 8 AM**!

---

# **🔹 11. Handling Errors in Shell Scripts**
### **✅ Example: Check if a File Exists**
```sh
#!/bin/bash
if [ -f "file.txt" ]; then
    echo "File exists!"
else
    echo "File not found!"
fi
```

---

# **🎯 Final Summary**
| **Concept** | **Command / Explanation** |
|------------|---------------------------|
| Create a script | `nano script.sh` |
| Run a script | `./script.sh` |
| Make script executable | `chmod +x script.sh` |
| Use a variable | `VAR_NAME="value"` |
| Read user input | `read VAR_NAME` |
| If-else condition | `[ condition ]` |
| For loop | `for i in ...` |
| While loop | `while [ condition ]` |
| Define a function | `function_name() { ... }` |
| Schedule a script | `crontab -e` |
