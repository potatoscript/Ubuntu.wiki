# **🚀 Ultimate Docker Containers Tutorial for Ubuntu**

## **📝 Introduction**
Docker is a **containerization platform** that allows you to package applications with all their dependencies into lightweight, portable containers. Containers ensure that applications run **consistently** across different environments, from development to production.

This tutorial covers **everything** you need to know about Docker on Ubuntu, from installation to managing containers like a pro. **No prior knowledge required!**

---

## **🔹 1. Installing Docker on Ubuntu**

### **✅ Step 1: Update the System**
Before installing Docker, update your package list:
```sh
sudo apt update && sudo apt upgrade -y
```

### **✅ Step 2: Install Required Dependencies**
```sh
sudo apt install apt-transport-https ca-certificates curl software-properties-common -y
```

### **✅ Step 3: Add Docker’s Official GPG Key**
```sh
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```

### **✅ Step 4: Add Docker’s Official Repository**
```sh
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

### **✅ Step 5: Install Docker Engine**
```sh
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io -y
```

### **✅ Step 6: Verify Docker Installation**
Run:
```sh
docker --version
```
If it prints a version number, Docker is installed successfully! 🎉

### **✅ Step 7: Enable and Start Docker Service**
```sh
sudo systemctl enable --now docker
```
Check if Docker is running:
```sh
sudo systemctl status docker
```

### **✅ Step 8: Allow Running Docker Without sudo**
By default, Docker commands require `sudo`. To allow your user to run Docker without `sudo`, add your user to the `docker` group:
```sh
sudo usermod -aG docker $USER
```
Log out and log back in for the changes to take effect.

---

## **🔹 2. Understanding Docker Components**

| Component  | Description |
|------------|-------------|
| **Docker Engine** | The core component that runs containers |
| **Docker CLI** | Command-line tool to manage Docker |
| **Docker Hub** | Cloud-based repository for Docker images |
| **Docker Images** | Read-only templates used to create containers |
| **Docker Containers** | Running instances of images |

---

## **🔹 3. Working with Docker Containers**

### **✅ Pull an Image from Docker Hub**
Example: Pull the official Ubuntu image:
```sh
docker pull ubuntu
```

### **✅ List Available Images**
```sh
docker images
```

### **✅ Run a Container**
To create and start a container interactively:
```sh
docker run -it ubuntu
```
📌 The `-it` flag allows interaction with the container’s shell.

### **✅ Run a Detached Container**
```sh
docker run -d nginx
```
📌 The `-d` flag runs the container in the background.

### **✅ List Running Containers**
```sh
docker ps
```

### **✅ Stop a Running Container**
```sh
docker stop <container_id>
```

### **✅ Remove a Container**
```sh
docker rm <container_id>
```

---

## **🔹 4. Managing Docker Images**

### **✅ Build a Custom Image**
Create a file named `Dockerfile` with the following content:
```dockerfile
FROM ubuntu
RUN apt update && apt install -y curl
CMD ["bash"]
```
Then build the image:
```sh
docker build -t myubuntu .
```

### **✅ List Docker Images**
```sh
docker images
```

### **✅ Remove an Image**
```sh
docker rmi myubuntu
```

---

## **🔹 5. Docker Volumes (Persistent Storage)**

### **✅ Create a Docker Volume**
```sh
docker volume create mydata
```

### **✅ Attach Volume to a Container**
```sh
docker run -d --name mycontainer -v mydata:/data ubuntu
```

### **✅ List Docker Volumes**
```sh
docker volume ls
```

### **✅ Remove a Volume**
```sh
docker volume rm mydata
```

---

## **🔹 6. Docker Networking**

### **✅ List Available Networks**
```sh
docker network ls
```

### **✅ Create a Custom Network**
```sh
docker network create mynetwork
```

### **✅ Connect a Container to a Network**
```sh
docker run -d --name mycontainer --network mynetwork nginx
```

### **✅ Inspect a Network**
```sh
docker network inspect mynetwork
```

### **✅ Remove a Network**
```sh
docker network rm mynetwork
```

---

## **🔹 7. Docker Compose (Multi-Container Setup)**
Docker Compose allows you to define and run multiple containers as a single application.

### **✅ Install Docker Compose**
```sh
sudo apt install docker-compose -y
```

### **✅ Example: Run a WordPress Site with MySQL**
Create a file named `docker-compose.yml`:
```yaml
version: '3'
services:
  wordpress:
    image: wordpress
    restart: always
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: user
      WORDPRESS_DB_PASSWORD: password
  db:
    image: mysql
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: password
      MYSQL_DATABASE: wordpress
      MYSQL_USER: user
      MYSQL_PASSWORD: password
```
Then start the application:
```sh
docker-compose up -d
```

### **✅ Stop Docker Compose**
```sh
docker-compose down
```

---

## **🎯 Final Summary**

| Command | Description |
|---------|-------------|
| `docker run -it ubuntu` | Run a container interactively |
| `docker ps` | List running containers |
| `docker images` | List available images |
| `docker rm <container_id>` | Remove a container |
| `docker rmi <image_id>` | Remove an image |
| `docker network create mynetwork` | Create a custom network |
| `docker-compose up -d` | Start multi-container setup |
