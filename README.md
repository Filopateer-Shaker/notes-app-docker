# 📝 Notes App Deployment using Docker & Docker Compose

## 📌 Project Overview
This project demonstrates containerizing and deploying a Flask-based Notes application using Docker and Docker Compose, with MariaDB as the backend database, deployed on AWS EC2.

The application was built, packaged as a Docker image, pushed to Docker Hub, and then deployed on a separate EC2 instance without transferring source code.

---

## 🧱 Architecture

- **Frontend + Backend:** Flask
- **Database:** MariaDB
- **Containerization:** Docker
- **Orchestration:** Docker Compose
- **Registry:** Docker Hub
- **Deployment Target:** AWS EC2 (Amazon Linux)

---

## 🐳 Step 1 — Containerize the Application

### Dockerfile

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY req.txt .

RUN pip install --no-cache-dir -r req.txt

COPY . .

EXPOSE 5000

CMD ["python", "app.py"]
```

---

## 🏗 Step 2 — Build Docker Image

```bash
docker build -t filopateer1shaker/notes-web:1.0 .
```

Verify:

```bash
docker images
```

---

## ☁️ Step 3 — Push Image to Docker Hub

```bash
docker login
docker push filopateer1shaker/notes-web:1.0
```

This allows deployment on any machine without transferring source code.

---

## 🖥 Step 4 — Prepare Target EC2 (Amazon Linux)

### Install Docker

```bash
sudo yum update -y
sudo yum install docker -y
sudo systemctl enable --now docker
sudo usermod -aG docker ec2-user
```

### Install Docker Compose (v2 plugin)

```bash
sudo mkdir -p /usr/local/lib/docker/cli-plugins

sudo curl -fL https://github.com/docker/compose/releases/latest/download/docker-compose-linux-$(uname -m) \
-o /usr/local/lib/docker/cli-plugins/docker-compose

sudo chmod +x /usr/local/lib/docker/cli-plugins/docker-compose
```

Verify installation:

```bash
docker compose version
```

---

## 📄 Step 5 — docker-compose.yml

```yaml
services:
  db:
    image: mariadb:10.6
    container_name: notes-db
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: rootpass
      MYSQL_DATABASE: notesdb
    volumes:
      - db_data:/var/lib/mysql

  web:
    image: filopateer1shaker/notes-web:1.0
    container_name: notes-web
    restart: always
    ports:
      - "5000:5000"
    environment:
      DB_HOST: db
      DB_USER: root
      DB_PASSWORD: rootpass
      DB_NAME: notesdb
      DB_PORT: "3306"
      SECRET_KEY: dev-secret-key-change-in-production
      DEBUG: "False"
    depends_on:
      - db

volumes:
  db_data:
```

---

## 🚀 Step 6 — Run the Application

```bash
docker compose up -d
```

This will:

* Pull required images
* Create network
* Start MariaDB container
* Start Flask application container

---

## 🌐 Step 7 — Access the Application

Open in browser:

```
http://EC2_PUBLIC_IP:5000
```

---

## ⚠️ Issue Faced During Deployment

Error:

```
Table 'notesdb.notes' doesn't exist
```

### Cause

Database container was not fully initialized when the application started for the first time.

### Fix

```bash
docker restart notes-web
```

This allows the app to reinitialize the database.

---

## 💾 Data Persistence

MariaDB volume:

```
db_data:/var/lib/mysql
```

Ensures database data is preserved even if containers restart.

---

## 🧠 DevOps Concepts Applied

* Application containerization
* Image registry usage (Docker Hub)
* Service orchestration using Docker Compose
* Infrastructure portability
* Environment-based configuration
* Volume persistence
* Multi-container architecture

---

## 🏁 Result

The Notes application is now:

* Fully containerized
* Portable across environments
* Deployable without transferring source code
* Running on AWS EC2 using Docker Compose
* Integrated with persistent MariaDB storage
