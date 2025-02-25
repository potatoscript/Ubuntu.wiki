# **💾 Database Management in Node.js on Ubuntu**  

## **📌 1. Introduction to Databases**  

Databases store and manage data for applications. There are **two main types**:  

✅ **SQL (Relational Databases)** – Structured, table-based (e.g., MySQL, PostgreSQL, SQLite)  
✅ **NoSQL (Non-Relational Databases)** – Flexible, document-based or key-value (e.g., MongoDB, Redis)  

### **Why Use a Database in Node.js?**  
- Store user information 📦  
- Manage app data 🗂️  
- Enable data persistence 🔄  
- Perform complex queries 📊  

---

## **📌 2. Setting Up MySQL on Ubuntu for Node.js**  

### **Step 1: Install MySQL Server**  
```bash
sudo apt update
sudo apt install mysql-server -y
```

### **Step 2: Secure MySQL Installation**  
```bash
sudo mysql_secure_installation
```
📌 Follow the prompts:  
- Set a **root password**  
- Remove **anonymous users**  
- Disallow **remote login**  
- Remove **test database**  
- Reload **privilege tables**  

### **Step 3: Log in to MySQL**  
```bash
sudo mysql -u root -p
```
Enter your **root password**.  

---

## **📌 3. Creating a MySQL Database & User**  

### **Step 1: Create a New Database**  
```sql
CREATE DATABASE node_db;
```

### **Step 2: Create a User & Grant Privileges**  
```sql
CREATE USER 'nodeuser'@'localhost' IDENTIFIED BY 'password123';
GRANT ALL PRIVILEGES ON node_db.* TO 'nodeuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

---

## **📌 4. Install MySQL Client for Node.js**  
In your Node.js project folder, run:  
```bash
npm install mysql2
```

### **Connecting Node.js to MySQL**  
Create a file `db.js`:  
```javascript
const mysql = require("mysql2");

const connection = mysql.createConnection({
    host: "localhost",
    user: "nodeuser",
    password: "password123",
    database: "node_db",
});

connection.connect((err) => {
    if (err) {
        console.error("Database connection failed:", err);
        return;
    }
    console.log("Connected to MySQL Database!");
});

module.exports = connection;
```
Run the script:  
```bash
node db.js
```
✅ If successful, it prints:  
```
Connected to MySQL Database!
```

---

## **📌 5. Creating a Table in MySQL from Node.js**  

Modify `db.js`:  
```javascript
const createTable = `CREATE TABLE IF NOT EXISTS users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100) UNIQUE
)`;

connection.query(createTable, (err, result) => {
    if (err) throw err;
    console.log("Users table created successfully!");
});
```
Run it:  
```bash
node db.js
```
✅ You have now created a **users** table!  

---

## **📌 6. Inserting Data into MySQL from Node.js**  
Modify `db.js`:  
```javascript
const insertUser = `INSERT INTO users (name, email) VALUES (?, ?)`;
const userData = ["Alice", "alice@example.com"];

connection.query(insertUser, userData, (err, result) => {
    if (err) throw err;
    console.log("User inserted successfully:", result.insertId);
});
```
Run:  
```bash
node db.js
```
✅ User inserted successfully!  

---

## **📌 7. Fetching Data from MySQL in Node.js**  
```javascript
connection.query("SELECT * FROM users", (err, results) => {
    if (err) throw err;
    console.log("User Data:", results);
});
```
Run it! 🚀  

---

## **📌 8. Updating & Deleting Data in MySQL**  

### **Updating Data**  
```javascript
const updateUser = `UPDATE users SET name = ? WHERE email = ?`;
connection.query(updateUser, ["Alice Johnson", "alice@example.com"], (err, result) => {
    if (err) throw err;
    console.log("User updated successfully!");
});
```

### **Deleting Data**  
```javascript
const deleteUser = `DELETE FROM users WHERE email = ?`;
connection.query(deleteUser, ["alice@example.com"], (err, result) => {
    if (err) throw err;
    console.log("User deleted successfully!");
});
```
Run and check the database!  

---

## **📌 9. Setting Up MongoDB on Ubuntu**  

### **Step 1: Install MongoDB**  
```bash
sudo apt install -y mongodb
sudo systemctl start mongodb
sudo systemctl enable mongodb
```

### **Step 2: Verify Installation**  
```bash
mongo --eval 'db.runCommand({ connectionStatus: 1 })'
```
✅ If successful, it prints connection details.  

---

## **📌 10. Installing MongoDB Client for Node.js**  
```bash
npm install mongoose
```

### **Connecting Node.js to MongoDB**  
Create `mongo.js`:  
```javascript
const mongoose = require("mongoose");

mongoose.connect("mongodb://localhost:27017/node_db", {
    useNewUrlParser: true,
    useUnifiedTopology: true,
});

const db = mongoose.connection;
db.once("open", () => console.log("Connected to MongoDB!"));
```
Run it:  
```bash
node mongo.js
```
✅ Connected to MongoDB!  

---

## **📌 11. Defining a Schema & Model in MongoDB**  
Modify `mongo.js`:  
```javascript
const userSchema = new mongoose.Schema({
    name: String,
    email: String,
});

const User = mongoose.model("User", userSchema);
```

---

## **📌 12. Inserting Data into MongoDB**  
```javascript
const newUser = new User({ name: "Bob", email: "bob@example.com" });

newUser.save().then(() => console.log("User added!"));
```
Run it! 🎉  

---

## **📌 13. Fetching, Updating & Deleting MongoDB Data**  

### **Fetching Data**  
```javascript
User.find().then((users) => console.log("Users:", users));
```

### **Updating Data**  
```javascript
User.updateOne({ email: "bob@example.com" }, { name: "Bob Smith" })
    .then(() => console.log("User updated!"));
```

### **Deleting Data**  
```javascript
User.deleteOne({ email: "bob@example.com" })
    .then(() => console.log("User deleted!"));
```
🔥 Run and check the database!  

---

## **📌 14. Summary of Node.js Database Management on Ubuntu**  

### **MySQL**  
✅ Install and configure MySQL  
✅ Connect Node.js to MySQL  
✅ Perform CRUD operations  

### **MongoDB**  
✅ Install and configure MongoDB  
✅ Connect Node.js to MongoDB  
✅ Perform CRUD operations  
