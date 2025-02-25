# **Node.js & JavaScript on Ubuntu**  

## **1. Introduction to Node.js & JavaScript**  
JavaScript is one of the most popular programming languages in the world. It is mainly used for:  
✅ Web Development (Front-end & Back-end)  
✅ Server-side Applications  
✅ API Development  
✅ Real-time Applications  

### **What is Node.js?**  
Node.js is a **runtime environment** that allows you to run JavaScript **outside the browser**, mainly on **servers**.  

---

## **2. Checking if Node.js is Installed on Ubuntu**  
Before installing, let's check if **Node.js** is already on your system.  

### **Step 1: Open the Terminal**  
Use **CTRL + ALT + T** to open the terminal.  

### **Step 2: Run this command to check if Node.js is installed**  
```bash
node -v
```
If you see output like **"v18.x.x"**, Node.js is already installed! 🎉  

If you see **"command not found"**, it means you need to install Node.js.  

---

## **3. Installing Node.js on Ubuntu**  

### **Method 1: Install from Ubuntu Repository (Easiest, but Not Latest Version)**  
Run the following command:  
```bash
sudo apt update && sudo apt install -y nodejs npm
```
Then, verify the installation:  
```bash
node -v
npm -v
```

### **Method 2: Install Latest Node.js Version (Recommended)**  
To install the latest version of Node.js, follow these steps:  

#### **Step 1: Install curl**  
```bash
sudo apt install curl -y
```

#### **Step 2: Download and Install Node.js**  
Run:  
```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```
This installs **Node.js 20** (latest version).  

#### **Step 3: Verify the Installation**  
```bash
node -v
npm -v
```
🎉 You have successfully installed Node.js!  

---

## **4. Writing and Running a JavaScript File in Node.js**  

### **Step 1: Create a JavaScript File**  
Run:  
```bash
nano hello.js
```
Type the following code:  
```javascript
console.log("Hello, Node.js on Ubuntu!");
```
Save the file by pressing **CTRL + X**, then **Y**, then **ENTER**.  

### **Step 2: Run the JavaScript File**  
```bash
node hello.js
```
You should see:  
```
Hello, Node.js on Ubuntu!
```
🎉 Congratulations! You just ran your first JavaScript program using Node.js!  

---

## **5. Using npm (Node Package Manager)**  
`npm` is Node.js's package manager, used to install libraries and dependencies.  

### **Step 1: Check npm Version**  
```bash
npm -v
```

### **Step 2: Install a Package (Example: Express.js)**  
```bash
npm install express
```
This installs `express`, a popular web framework.  

### **Step 3: Check Installed Packages**  
```bash
npm list
```

### **Step 4: Uninstall a Package**  
```bash
npm uninstall express
```

---

## **6. Setting Up a Node.js Project with npm**  

### **Step 1: Create a Project Folder**  
```bash
mkdir mynodeapp
cd mynodeapp
```

### **Step 2: Initialize a Node.js Project**  
```bash
npm init -y
```
This creates a `package.json` file, which stores project settings.  

### **Step 3: Install Dependencies**  
```bash
npm install express dotenv
```
This installs:  
✔️ `express` – Web framework  
✔️ `dotenv` – Manages environment variables  

---

## **7. Building a Simple Web Server with Node.js**  
Now, let's build a simple **Node.js web server** using Express.js.  

### **Step 1: Create a File for the Server**  
```bash
nano server.js
```
### **Step 2: Add the Following Code**  
```javascript
const express = require("express");
const app = express();

app.get("/", (req, res) => {
    res.send("Hello, World! This is my first Node.js server on Ubuntu!");
});

app.listen(3000, () => {
    console.log("Server is running on http://localhost:3000");
});
```
Save and close the file.  

### **Step 3: Run the Server**  
```bash
node server.js
```
You should see:  
```
Server is running on http://localhost:3000
```
🎉 Open **http://localhost:3000** in your browser, and you will see:  
```
Hello, World! This is my first Node.js server on Ubuntu!
```
🔥 You just built your first Node.js web server! 🔥  

---

## **8. Using Nodemon for Automatic Server Restart**  
Normally, you need to restart the server manually after making changes. `nodemon` automatically restarts the server when changes are detected.  

### **Step 1: Install nodemon**  
```bash
npm install -g nodemon
```

### **Step 2: Run the Server with nodemon**  
```bash
nodemon server.js
```
Now, whenever you change `server.js`, nodemon will restart it automatically.  

---

## **9. Using Node.js for File Management**  
You can use Node.js to read and write files.  

### **Step 1: Create a File Handling Script**  
```bash
nano file.js
```
### **Step 2: Add the Following Code**  
```javascript
const fs = require("fs");

fs.writeFileSync("example.txt", "Hello, this is Node.js writing a file!");
console.log("File created successfully!");

const content = fs.readFileSync("example.txt", "utf-8");
console.log("File content:", content);
```
### **Step 3: Run the Script**  
```bash
node file.js
```
This will:  
✔️ Create a file `example.txt`  
✔️ Write text inside it  
✔️ Read and display the content  

---

## **10. Running JavaScript in the Browser vs. Node.js**  
### **Running in the Browser**  
- JavaScript runs inside an HTML file  
- Uses `document` and `window` objects  

### **Running in Node.js**  
- JavaScript runs in the terminal  
- Uses `fs`, `http`, and `process` modules  

---

## **11. Deploying a Node.js App on Ubuntu Server**  
To deploy your Node.js app:  
1️⃣ Upload your code to **GitHub**  
2️⃣ Clone it on your server:  
   ```bash
   git clone https://github.com/your-repo.git
   ```
3️⃣ Install dependencies:  
   ```bash
   npm install
   ```
4️⃣ Run the app:  
   ```bash
   node server.js
   ```
5️⃣ (Optional) Use **PM2** to keep it running:  
   ```bash
   npm install -g pm2
   pm2 start server.js
   ```

---

## **12. Summary of Node.js & JavaScript on Ubuntu**  
✅ Install Node.js and npm  
✅ Run JavaScript files with Node.js  
✅ Manage packages with npm  
✅ Build a web server using Express.js  
✅ Automate server restarts with nodemon  
✅ Read and write files using fs module  
✅ Deploy Node.js applications  
