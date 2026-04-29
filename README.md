# 🐳 Docker


A **complete beginner-friendly guide** to Docker with concepts, diagrams, and commands.

---

# 📦 What is a Container?

A **container** is a lightweight package that includes:
- Application code  
- Libraries  
- Dependencies  

👉 It ensures your app runs the same everywhere.

```text
[ Code + Libraries + Dependencies ]
                ↓
            Container
                ↓
        Runs on Any System
```

### 🧠 Real Life Example:
If your app works on your laptop → it will also work on server using container.

---

# 🧱 What is an Image?

An **image** is a blueprint used to create containers.

```text
Image (Template)
      ↓
docker run
      ↓
Container (Running App)
```

### Example:
```bash
docker run nginx
```

---

# 🐳 What is Docker?

Docker is a platform that helps you:
- Build containers  
- Run applications  
- Deploy easily  

👉 Solves: ❌ "Works on my machine" problem

---

# 🔑 Core Concepts

| Concept | Meaning |
|--------|--------|
| Image | Template |
| Container | Running app |
| Volume | Data storage |
| Dockerfile | Instructions to build image |

---

# ⚙️ Docker Basic Commands

## 🚀 Run Container
```bash
docker run -it ubuntu
```
👉 Runs Ubuntu container in interactive mode

---

## 📋 List Containers
```bash
docker ps       # running
docker ps -a    # all
```

---

## ⛔ Stop & Remove
```bash
docker stop my_container
docker rm my_container
```

---

## 🔗 Access Container
```bash
docker exec -it my_container bash
```

---

# 🌐 Port Mapping

```bash
docker run -d -p 8080:80 nginx
```

```text
Your Browser → localhost:8080 → Container:80
```

👉 Access app from browser

---

# 📦 Docker Images

## Commands
```bash
docker pull nginx
docker images
docker rmi nginx
```

## Naming Format
```text
username/app:version
```

---

# 🌐 Docker Networking

Docker allows containers to communicate.

```text
Container1 ↔ Container2 (same network)
```

## Create Network
```bash
docker network create mynet
```

## Run in Network
```bash
docker run -d --network mynet nginx
```

---

# 💾 Docker Volumes

## Without Volume
```text
Container deleted → Data lost ❌
```

## With Volume
```text
Container deleted → Data safe ✅
```

## Commands
```bash
docker volume create my_volume
docker volume ls
docker volume rm my_volume
```

## Use Volume
```bash
docker run -d -v my_volume:/data nginx
```

---

# 🏗️ Dockerfile

Dockerfile = Instructions to build image

```dockerfile
FROM ubuntu
RUN apt update
RUN apt install -y nginx
CMD ["nginx", "-g", "daemon off;"]
```

## Build Image
```bash
docker build -t myimage .
```

## Run Image
```bash
docker run myimage
```

---

# ⚙️ Docker Compose

Used to run **multiple containers together**

```text
Frontend + Backend + Database
            ↓
     docker-compose up
```

## Command
```bash
docker-compose up --build
```

---

# 🎯 Real Workflow

```text
Write Code
   ↓
Create Dockerfile
   ↓
Build Image
   ↓
Run Container
   ↓
Deploy Anywhere 🚀
```

---

# 🎯 Summary

- Container = Running application  
- Image = Template  
- Docker = Platform  
- Volume = Persistent storage  

---

Docker_Beginner_Notes 
