# DevOps Project 1 - Static Website Deployment on AWS EC2

## 📌 Project Overview

This project demonstrates how to deploy a static website on an AWS EC2 instance using NGINX as a web server.

The goal of this project is to understand:
- Linux basics
- EC2 instance setup
- NGINX installation and configuration
- Port and security group configuration
- Static file hosting

---

## 🏗 Architecture

User → Internet → AWS Security Group → EC2 (NGINX) → Static Files (/var/www/html)

---

## 🛠 Technologies Used

- AWS EC2 (Ubuntu 22.04)
- NGINX
- Git & GitHub
- HTML, CSS, JavaScript
- Linux Commands

---

## 🚀 Deployment Steps

### 1️⃣ Launch EC2 Instance
- Ubuntu 22.04
- Open ports:
  - 22 (SSH)
  - 80 (HTTP)

### 2️⃣ Connect to EC2
```bash
ssh -i key.pem ubuntu@your-ec2-ip
```

### 3️⃣ Install NGINX
```bash
sudo apt update
sudo apt install nginx -y
```

### 4️⃣ Verify NGINX
```bash
sudo systemctl status nginx
```

Visit:
http://your-ec2-ip

### 5️⃣ Deploy Static Website

Remove default file:
```bash
sudo rm /var/www/html/index.nginx-debian.html
```

Clone repository:
```bash
git clone <repo-url>
```

Copy files:
```bash
sudo cp -r devops-project-1-static-site/* /var/www/html/
```

Restart NGINX:
```bash
sudo systemctl restart nginx
```

---

## 📂 Project Structure

```
devops-project-1-static-site/
│
├── index.html
├── style.css
├── script.js
└── README.md
```

---

## 🔎 Key Concepts Learned

- What happens when hitting http://IP
- Role of port 80
- How NGINX serves static files
- Linux file structure
- Security group configuration
- Web server fundamentals

---


## 🎯 Outcome

Successfully deployed a static website on AWS EC2 using NGINX.
