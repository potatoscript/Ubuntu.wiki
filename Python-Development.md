# **Python & Development on Ubuntu**  

## **1. Introduction to Python on Ubuntu**  
Python is one of the most popular programming languages used for:  
✅ Web Development  
✅ Data Science  
✅ Automation  
✅ Artificial Intelligence  
✅ System Administration  

Ubuntu comes **pre-installed** with Python, but we will **verify** and set it up **properly** in the best way possible!  

---

## **2. Checking if Python is Installed on Ubuntu**  
Before installing anything, check if Python is already installed:  
```bash
python3 --version
```
If you see output like **"Python 3.x.x"**, Python is already installed! 🎉  

---

## **3. Installing Python on Ubuntu**  
If Python is not installed or needs an update, follow these steps:  

### **Step 1: Update Your System**  
First, update Ubuntu to ensure we get the latest software:  
```bash
sudo apt update && sudo apt upgrade -y
```

### **Step 2: Install Python**  
Run:  
```bash
sudo apt install -y python3 python3-pip python3-venv
```
This installs:  
✔️ `python3` – The latest Python version  
✔️ `pip3` – Python’s package manager  
✔️ `venv` – For creating virtual environments  

### **Step 3: Verify Python Installation**  
```bash
python3 --version
```
You should see **"Python 3.x.x"** 🎉  

---

## **4. Setting Up a Python Virtual Environment**  
A **virtual environment** keeps different Python projects separate so they don’t interfere with each other.  

### **Step 1: Create a New Virtual Environment**  
```bash
python3 -m venv myproject-env
```
This creates a **myproject-env** folder.  

### **Step 2: Activate the Virtual Environment**  
```bash
source myproject-env/bin/activate
```
You'll see `(myproject-env)` appear in the terminal, meaning the virtual environment is active!  

### **Step 3: Deactivate the Virtual Environment**  
```bash
deactivate
```
This returns you to the normal system environment.  

---

## **5. Writing and Running a Python Script**  
### **Step 1: Create a Python File**  
Run:  
```bash
nano hello.py
```
Type the following code inside the file:  
```python
print("Hello, Ubuntu!")
```
Save the file by pressing **CTRL + X**, then **Y**, then **ENTER**.  

### **Step 2: Run the Script**  
```bash
python3 hello.py
```
Output:  
```
Hello, Ubuntu!
```
🎉 Congratulations! You ran your first Python script on Ubuntu!  

---

## **6. Installing Python Packages with pip**  
Python has a package manager called **pip**, which allows you to install libraries.  

### **Step 1: Install a Package (Example: Requests)**  
```bash
pip3 install requests
```
This installs `requests`, a library for making HTTP requests.  

### **Step 2: Check Installed Packages**  
```bash
pip3 list
```
This shows all installed packages.  

### **Step 3: Uninstall a Package**  
```bash
pip3 uninstall requests
```

---

## **7. Setting Up a Python Development Environment**  
For professional Python development, install these tools:  

### **Step 1: Install Git**  
```bash
sudo apt install git -y
```
Verify with:  
```bash
git --version
```

### **Step 2: Install VS Code (Optional, Recommended IDE)**  
```bash
sudo snap install --classic code
```
Then open VS Code with:  
```bash
code
```

---

## **8. Using Python for Web Development on Ubuntu**  
Python has many web frameworks. The most popular is **Flask**.  

### **Step 1: Install Flask**  
```bash
pip3 install flask
```

### **Step 2: Create a Flask Web App**  
Create a new Python file:  
```bash
nano app.py
```
Paste the following code:  
```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return "Hello, Flask on Ubuntu!"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```
Save the file.  

### **Step 3: Run the Flask App**  
```bash
python3 app.py
```
You will see output like:  
```
Running on http://0.0.0.0:5000/
```
Open **http://localhost:5000** in your browser, and you will see:  
```
Hello, Flask on Ubuntu!
```
🎉 Your first Python web app is running on Ubuntu!  

---

## **9. Using Python for Automation on Ubuntu**  
Python can automate system tasks like file management, backups, and scheduling.  

### **Example: Rename All Files in a Directory**  
Create a Python file:  
```bash
nano rename.py
```
Add this code:  
```python
import os

files = os.listdir()
for file in files:
    if file.endswith(".txt"):
        os.rename(file, "new_" + file)

print("Files renamed successfully!")
```
Save and run:  
```bash
python3 rename.py
```
This renames all `.txt` files by adding `new_` at the beginning.  

---

## **10. Scheduling Python Scripts with Cron Jobs**  
You can run Python scripts automatically using **cron jobs**.  

### **Step 1: Open the Crontab Editor**  
```bash
crontab -e
```

### **Step 2: Add a New Cron Job**  
Add this line at the bottom to run `script.py` every minute:  
```
* * * * * /usr/bin/python3 /home/user/script.py
```
Save and exit. This will execute your script every minute! 🎉  

---

## **11. Debugging Python on Ubuntu**  
If you run into errors, use Python's built-in debugger (`pdb`).  

### **Step 1: Add Breakpoints in Your Code**  
Modify your script:  
```python
import pdb

x = 10
pdb.set_trace()  # Debugging starts here
y = 20
print(x + y)
```

### **Step 2: Run the Script in Debug Mode**  
```bash
python3 script.py
```
Use commands like:  
- `n` (Next line)  
- `p x` (Print variable `x`)  
- `q` (Quit debugger)  

---

## **12. Using Jupyter Notebook on Ubuntu**  
Jupyter Notebook is an interactive coding environment used in **data science** and **machine learning**.  

### **Step 1: Install Jupyter Notebook**  
```bash
pip3 install jupyter
```

### **Step 2: Start Jupyter Notebook**  
```bash
jupyter notebook
```
This will open Jupyter in your browser. 🎉  

---

## **13. Advanced Python Features on Ubuntu**  
🔹 **Multi-threading** – Run multiple tasks in parallel  
🔹 **Async Programming** – Speed up network requests  
🔹 **Machine Learning** – Use TensorFlow, PyTorch  
🔹 **Database Integration** – Use SQLite, PostgreSQL  

---

## **14. Summary of Python Development on Ubuntu**  
✅ Install and set up Python  
✅ Create virtual environments  
✅ Write and run Python scripts  
✅ Use pip for package management  
✅ Develop web apps with Flask  
✅ Automate tasks with cron jobs  
✅ Use Jupyter for data science  
