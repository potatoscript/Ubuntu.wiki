# **Ubuntu Installation Guide**  
This guide will walk you through the **installation of Ubuntu** on **WSL2 (Windows Subsystem for Linux)**, **a Virtual Machine (VM)**, and **bare-metal hardware (direct installation on your computer)**.  

---  

## **1️⃣ Installing Ubuntu on WSL2 (Windows Subsystem for Linux)**
**This method allows you to run Ubuntu inside Windows without needing a separate computer or a virtual machine.**  

### ✅ **Step 1: Enable WSL2 on Windows**
1. **Open PowerShell as Administrator**  
   - Click on the **Start Menu** → Search for **PowerShell** → Right-click on it → Select **Run as Administrator**.  

2. **Run the following command to enable WSL:**  
   ```powershell
   wsl --install
   ```
   - This installs **WSL2** and **Ubuntu** by default.  
   - If Ubuntu is not installed automatically, install it manually in the next step.  

3. **Restart your computer** to apply the changes.  

---

### ✅ **Step 2: Install Ubuntu from the Microsoft Store**
1. Open the **Microsoft Store** from the **Start Menu**.  
2. Search for **Ubuntu**.  
3. Click **Get** or **Install** and wait for the download to finish.  

---

### ✅ **Step 3: Set Up Ubuntu on WSL**
1. Open **Ubuntu** from the Start Menu.  
2. Wait for it to initialize (this happens only the first time).  
3. Create a new **username** and **password** (used to log into Ubuntu).  
4. Done! 🎉 You can now use Ubuntu on Windows!  

---

## **2️⃣ Installing Ubuntu on a Virtual Machine (VM)**
**A Virtual Machine lets you run Ubuntu inside a window on your computer, like an app. This is useful if you want to test Ubuntu without changing your computer.**  

### ✅ **Step 1: Download VirtualBox**
1. Go to the [[official VirtualBox website](https://www.virtualbox.org/)](https://www.virtualbox.org/).  
2. Click **Download VirtualBox** and choose the version for your operating system (Windows, macOS, or Linux).  
3. Install VirtualBox by following the on-screen instructions.  

---

### ✅ **Step 2: Download Ubuntu ISO**
1. Go to the [[official Ubuntu website](https://ubuntu.com/download/desktop)](https://ubuntu.com/download/desktop).  
2. Click **Download Ubuntu** (choose the latest version).  
3. Save the file (it will be a **.iso** file, which is the installation image of Ubuntu).  

---

### ✅ **Step 3: Create a Virtual Machine**
1. Open **VirtualBox**.  
2. Click **New** to create a new virtual machine.  
3. Set these options:  
   - **Name:** Ubuntu  
   - **Type:** Linux  
   - **Version:** Ubuntu (64-bit)  
4. Click **Next** and allocate at least **4 GB RAM** (4096 MB).  
5. Click **Next** and choose **Create a virtual hard disk** → Select at least **20 GB**.  
6. Click **Create** to finish.  

---

### ✅ **Step 4: Install Ubuntu on the Virtual Machine**
1. Select your new **Ubuntu VM** and click **Start**.  
2. A window will pop up asking for an **ISO file** → Select the Ubuntu **.iso** file you downloaded earlier.  
3. Click **Start**.  

---

### ✅ **Step 5: Install Ubuntu**
1. Once Ubuntu boots up, click **Install Ubuntu**.  
2. Choose your **language** and click **Continue**.  
3. Choose **Normal installation** and check **Download updates while installing Ubuntu**.  
4. Click **Erase disk and install Ubuntu** (this only affects the virtual machine, not your real computer).  
5. Click **Continue** and select your **timezone**.  
6. Create a **username** and **password** → Click **Continue**.  
7. Wait for the installation to complete, then click **Restart Now**.  

🎉 Done! You now have Ubuntu running in a Virtual Machine!  

---

## **3️⃣ Installing Ubuntu on a Physical Computer (Bare Metal)**
**This method installs Ubuntu as the main operating system on your computer. WARNING: This will erase everything on your hard drive!**  

### ✅ **Step 1: Download Ubuntu ISO**
1. Visit [[Ubuntu's official website](https://ubuntu.com/download/desktop)](https://ubuntu.com/download/desktop).  
2. Click **Download Ubuntu** and save the **.iso** file.  

---

### ✅ **Step 2: Create a Bootable USB**
1. Download **Rufus** from [[rufus.ie](https://rufus.ie/)](https://rufus.ie/).  
2. Plug in a **USB drive** (at least **8 GB**).  
3. Open **Rufus** and select:  
   - **Device:** Your USB drive  
   - **Boot selection:** Select the Ubuntu **.iso** file  
   - **Partition scheme:** Choose **GPT** (for most modern computers)  
   - Click **Start** and wait for the process to complete.  

---

### ✅ **Step 3: Boot from the USB Drive**
1. Restart your computer and enter **BIOS** (Press **F2**, **F12**, or **Delete**, depending on your computer).  
2. Find the **Boot Order** settings and set **USB Drive** as the first option.  
3. Save and exit (usually by pressing **F10**).  

---

### ✅ **Step 4: Install Ubuntu**
1. When the Ubuntu installer starts, select **Install Ubuntu**.  
2. Choose your **language** and click **Continue**.  
3. Select **Normal installation** and check **Download updates while installing Ubuntu**.  
4. Choose **Erase disk and install Ubuntu** (⚠️ This will erase all your data).  
5. Select your **timezone**.  
6. Create a **username** and **password**.  
7. Click **Install Now** and wait for the installation to finish.  
8. Once done, click **Restart Now** and remove the USB drive when prompted.  

🎉 **Congratulations! Ubuntu is now installed on your computer!** 🚀  

---

## **Final Thoughts**
🔹 **WSL2 (Windows Subsystem for Linux)** → Best for using Ubuntu inside Windows without changing your system.  
🔹 **Virtual Machine (VM)** → Best for testing Ubuntu without installing it permanently.  
🔹 **Bare Metal Installation** → Best if you want Ubuntu as your main operating system.  


---

# home

* [Install WSL](#Install-WSL)
* [Download Ubuntu](#Download-Ubuntu)
* [Configure Ubuntu](#Configure-Ubuntu)
* [Install package](#Install-package)
* [Customizing Terminal Preview](#Customizing-Terminal)

### Install-WSL
1. Search for Windows PowerShell in your Windows search bar, then select Run as administrator.
2. At the command prompt type: `wsl --install`
3. restart your computer.

[home](#home)
### Download-Ubuntu
1. opening the Microsoft store app and searching for Ubuntu.
2. download it
```
There is a single command that will install both WSL and Ubuntu at the same time.
wsl --install -d ubuntu
```

[home](#home)
### Configure-Ubuntu
1. `sudo apt update`
2. `sudo apt upgrade`

[home](#home)
### Install-package
1. Use how to install [bpython](https://pypi.org/project/bpython/), a simple python interpreter as example
2. `sudo apt update` To check that you have the latest package lists
3. `sudo apt install bpython` 
4. `bpython` to run the package

[home](#home)
### Customizing-Terminal
1. installing Windows Terminal Preview to get the most user-friendly setup. You can find it in the [Microsoft Store](https://www.microsoft.com/en-us/p/windows-terminal-preview/9n8g5rfz9xk3?activetab=pivot:overviewtab).
2. Windows Terminal allows you to open multiple Terminal instances as tabs, so you can have PowerShell running alongside Ubuntu. It also includes a number of customisation options.





