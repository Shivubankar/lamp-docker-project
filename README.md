![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white)
![Apache](https://img.shields.io/badge/Apache-CA2131?style=for-the-badge&logo=apache&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Made with ❤️ by Shivakumar](https://img.shields.io/badge/Made%20with%20%E2%9D%A4%EF%B8%8F%20by-Shivakumar-blueviolet?style=for-the-badge)
# 🚀 Dockerized LAMP Stack Project

This project demonstrates the deployment of a full LAMP (Linux, Apache, MariaDB, PHP) stack using Docker and Docker Compose.

## 🧠 Stack Components
- **Apache + PHP 7.4**: Custom container using the official `php:7.4-apache` image
- **MariaDB 10.5**: MySQL-compatible relational database (ARM/M1 compatible)
- **Docker Compose**: For orchestrating multi-container deployment

## 📁 Folder Structure
```
lamp-docker-project/
├── apache-php/
│   ├── Dockerfile
│   └── index.php
├── docker-compose.yaml
└── README.md
```

## ⚙️ How to Run the Project
1. **Clone the Repository**
```bash
git clone https://github.com/<your-username>/lamp-docker-project.git
cd lamp-docker-project
```

2. **Build and Start the Containers**
```bash
docker-compose up --build -d
```

3. **Verify in Browser or Terminal**
- Open in browser: http://localhost:8080
- Or run:
```bash
curl http://localhost:8080
```
✅ If successful, you’ll see:
```
✅ Connected to MySQL successfully!
```

4. **Stop the Containers**
```bash
docker-compose down
```

## 📌 What This Project Proves
- Real-world containerization of a LAMP application
- Dockerfile usage for custom Apache+PHP setup
- Multi-container networking using Docker Compose
- Database connectivity between services inside a Docker network
- Fully ARM (M1/M2 Mac) compatible using MariaDB

## 🎯 Use Case
Great for DevOps beginners to demonstrate:
- Docker fundamentals
- Service orchestration
- Networking in containers
- Legacy app modernization

## 👨‍💻 Created By
**Shivakumar S H**  
Fresher | AWS Cloud & DevOps Engineer  
🔗 [GitHub](https://github.com/Shivubankar)  
📫 shivubankar59@gmail.com
