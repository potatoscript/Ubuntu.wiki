# **Virtualization on Ubuntu**  

## **1. Introduction to Virtualization**  
Virtualization allows you to run multiple operating systems on a single machine using virtual machines (VMs). Ubuntu supports various virtualization technologies, including:  
- **KVM (Kernel-based Virtual Machine)** – A built-in Linux hypervisor  
- **VirtualBox** – A user-friendly virtualization tool  
- **VMware Workstation** – A professional-grade virtualization solution  

---

## **2. Installing KVM on Ubuntu**  
KVM is the recommended virtualization technology for Ubuntu because it is integrated into the Linux kernel and provides high performance.  

### **Step 1: Check if Your CPU Supports Virtualization**  
Run the following command to check for virtualization support:  
```bash
egrep -c '(vmx|svm)' /proc/cpuinfo
```  
- If the output is **0**, your CPU **does not** support virtualization.  
- If the output is **1 or more**, your CPU **supports** virtualization.  

### **Step 2: Install KVM and Required Packages**  
```bash
sudo apt update
sudo apt install -y qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virt-manager
```

### **Step 3: Add Your User to the libvirt Group**  
This step allows you to manage virtual machines without using `sudo`.  
```bash
sudo usermod -aG libvirt $(whoami)
newgrp libvirt
```

### **Step 4: Enable and Start the libvirt Service**  
```bash
sudo systemctl enable --now libvirtd
```

### **Step 5: Verify KVM Installation**  
Run:  
```bash
virsh list --all
```
If no errors appear, KVM is successfully installed. 🎉  

---

## **3. Installing VirtualBox on Ubuntu**  
VirtualBox is a cross-platform virtualization tool with an easy-to-use interface.  

### **Step 1: Install VirtualBox**  
```bash
sudo apt update
sudo apt install -y virtualbox
```

### **Step 2: Verify VirtualBox Installation**  
```bash
virtualbox --help
```
If VirtualBox is installed correctly, it will show version information.  

### **Step 3: Install VirtualBox Extension Pack (Optional)**  
This enables USB 3.0, remote desktop, and other features.  
```bash
wget https://download.virtualbox.org/virtualbox/6.1.32/Oracle_VM_VirtualBox_Extension_Pack-6.1.32.vbox-extpack
sudo VBoxManage extpack install Oracle_VM_VirtualBox_Extension_Pack-6.1.32.vbox-extpack
```

---

## **4. Creating a Virtual Machine in VirtualBox**  
1. Open **VirtualBox**.  
2. Click **New** and enter a name for your VM.  
3. Choose the OS type (e.g., **Ubuntu 64-bit**).  
4. Allocate RAM (at least **2GB** recommended).  
5. Create a **virtual hard disk** (default settings are fine).  
6. Select your **Ubuntu ISO** file.  
7. Start the VM and install Ubuntu as you would on a real PC.  

---

## **5. Managing Virtual Machines in KVM**  
KVM uses `virt-manager` (GUI) and `virsh` (CLI) to manage VMs.  

### **Creating a VM with Virt-Manager (GUI)**  
1. Open **Virt-Manager** (`virt-manager` command).  
2. Click **Create a new virtual machine**.  
3. Select **Local install media (ISO)**.  
4. Browse and select your **Ubuntu ISO**.  
5. Allocate RAM and CPU cores.  
6. Create a new **disk image**.  
7. Click **Finish** to start the VM.  

### **Creating a VM with Virsh (CLI)**  
```bash
sudo virt-install \
  --name myvm \
  --ram 2048 \
  --vcpus 2 \
  --disk path=/var/lib/libvirt/images/myvm.qcow2,size=20 \
  --cdrom /path/to/ubuntu.iso \
  --os-variant ubuntu22.04 \
  --network bridge=virbr0,model=virtio
```
This will create a VM named **myvm** with **2GB RAM, 2 CPUs, and a 20GB disk**.  

---

## **6. Managing Virtual Machines**  
### **List All Running Virtual Machines**  
```bash
virsh list --all
```
### **Start a Virtual Machine**  
```bash
virsh start myvm
```
### **Shut Down a Virtual Machine**  
```bash
virsh shutdown myvm
```
### **Delete a Virtual Machine**  
```bash
virsh undefine myvm
rm -f /var/lib/libvirt/images/myvm.qcow2
```

---

## **7. Snapshots and Backups**  
### **Taking a VM Snapshot (KVM)**  
```bash
virsh snapshot-create-as --domain myvm --name snapshot1 --description "Backup before update"
```

### **Restoring a Snapshot**  
```bash
virsh snapshot-revert myvm snapshot1
```

---

## **8. Performance Optimization**  
- **Use Virtio drivers** for better disk and network performance.  
- **Allocate enough CPU and RAM** based on workload.  
- **Use SSD storage** for faster disk operations.  
- **Enable CPU Passthrough** for better performance.  

