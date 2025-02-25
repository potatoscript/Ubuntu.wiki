# **📦 Ubuntu Package Management**  

Ubuntu uses **package management** to install, update, and remove software efficiently. This guide provides a **complete** step-by-step explanation of package management in Ubuntu, using both **APT (Advanced Package Tool)** and **Snap**. 🚀  

---

## **1️⃣ Understanding Package Managers in Ubuntu**  

Ubuntu primarily uses two package management systems:  

| **Package Manager** | **Description** |
|----------------|------------------------------|
| `APT (Advanced Package Tool)` | The default package manager for installing, updating, and removing software from Ubuntu’s official repositories. Uses `.deb` packages. |
| `Snap` | A universal package system developed by Canonical. Snap packages are **self-contained** and include all dependencies. |
| `Flatpak` | An alternative to Snap, commonly used for desktop applications. |

---

## **2️⃣ Using APT for Package Management**  

### **📌 Updating and Upgrading Packages**  

Before installing new software, always update the package list and upgrade existing software:  

```sh
sudo apt update    # Refresh package lists
sudo apt upgrade   # Install available updates
```

🔹 **Update** only refreshes package information, while **upgrade** installs updates.  

📌 **Example:**  
```sh
sudo apt update && sudo apt upgrade -y
```
The `-y` flag **automatically confirms** the upgrade.

---

### **📌 Installing Packages Using APT**  

To install a package, use:  
```sh
sudo apt install package_name
```

📌 **Example:**  
```sh
sudo apt install git  # Install Git
sudo apt install curl # Install Curl
```

🔹 **Install multiple packages at once:**  
```sh
sudo apt install git curl wget
```

---

### **📌 Searching for Packages**  

To find a package:  
```sh
apt search package_name
```

📌 **Example:**  
```sh
apt search vscode
```

To get details about a package:  
```sh
apt show package_name
```

---

### **📌 Removing Packages**  

To remove a package:  
```sh
sudo apt remove package_name
```

📌 **Example:**  
```sh
sudo apt remove git  # Remove Git
```

To remove a package **and its configuration files**:  
```sh
sudo apt purge package_name
```

To remove **unused dependencies**:  
```sh
sudo apt autoremove
```

---

### **📌 Checking Installed Packages**  

To list all installed packages:  
```sh
dpkg --list
```

To check if a specific package is installed:  
```sh
dpkg -l | grep package_name
```

📌 **Example:**  
```sh
dpkg -l | grep git  # Check if Git is installed.
```

---

## **3️⃣ Using Snap for Package Management**  

Snap is useful for installing **isolated, sandboxed applications**.  

### **📌 Installing Snap**  

If Snap is not installed, install it with:  
```sh
sudo apt install snapd
```

---

### **📌 Installing Packages Using Snap**  

To install a package:  
```sh
sudo snap install package_name
```

📌 **Example:**  
```sh
sudo snap install vscode --classic  # Install Visual Studio Code
```

The `--classic` flag allows Snap to access system resources.  

---

### **📌 Listing Installed Snap Packages**  

To see all installed Snap packages:  
```sh
snap list
```

---

### **📌 Updating Snap Packages**  

To update all Snap packages:  
```sh
sudo snap refresh
```

To update a specific package:  
```sh
sudo snap refresh package_name
```

---

### **📌 Removing Snap Packages**  

To uninstall a Snap package:  
```sh
sudo snap remove package_name
```

📌 **Example:**  
```sh
sudo snap remove vscode  # Remove VS Code
```

---

## **4️⃣ Using Flatpak for Package Management (Optional)**  

Flatpak is another universal package format similar to Snap.  

### **📌 Installing Flatpak**  
```sh
sudo apt install flatpak
```

### **📌 Adding the Flathub Repository**  
```sh
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```

### **📌 Installing Flatpak Applications**  
```sh
flatpak install flathub package_name
```

### **📌 Listing Installed Flatpak Apps**  
```sh
flatpak list
```

### **📌 Running a Flatpak App**  
```sh
flatpak run package_name
```

### **📌 Removing a Flatpak App**  
```sh
flatpak uninstall package_name
```

---

## **5️⃣ Managing Software Repositories**  

Ubuntu **stores packages** in repositories, which can be managed manually.  

### **📌 Adding a New Repository**  
```sh
sudo add-apt-repository ppa:repository_name
```

📌 **Example:**  
```sh
sudo add-apt-repository ppa:deadsnakes/ppa  # Add Python repository.
```

### **📌 Removing a Repository**  
```sh
sudo add-apt-repository --remove ppa:repository_name
```

To manually edit the repository list:  
```sh
sudo nano /etc/apt/sources.list
```

---

## **6️⃣ Handling Broken Packages**  

If package installation fails, try:  
```sh
sudo apt --fix-broken install
```

If a package is **partially installed**, force remove it:  
```sh
sudo dpkg --configure -a
```

To remove **locked processes**, run:  
```sh
sudo rm /var/lib/dpkg/lock
```

---

## **🔚 Summary**  

✅ **Key Takeaways:**  
- Use `sudo apt install package_name` to install **.deb** packages.  
- Use `sudo snap install package_name` for **Snap** applications.  
- Use `sudo apt update && sudo apt upgrade` to **update all software**.  
- Use `sudo apt remove package_name` to **uninstall software**.  
- Use `snap list` and `flatpak list` to **manage universal apps**.  
