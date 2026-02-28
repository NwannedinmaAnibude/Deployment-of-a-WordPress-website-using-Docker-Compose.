# 🚀 Cloudboosta WordPress Deployment

## Project Overview
This repository contains the containerized deployment of the **Cloudboosta** business-critical website. As the DevOps Engineer for this project, I have orchestrated a seamless, scalable, and reproducible environment using **Docker Compose**.

By containerizing the WordPress application and its MariaDB database, we ensure that developers can collaborate without environmental conflicts, ensuring "it works on my machine" every time.

---

## 🏗️ Architecture
The deployment consists of two primary services:
1.  **WordPress Application**: High-performance PHP-based web server.
2.  **MariaDB Database**: Reliable relational database for content storage.
3.  **Docker Volumes**: Persistent storage for both the database and the WordPress uploads directory to prevent data loss.

---

## 🛠️ Prerequisites
Before running this project, ensure you have the following installed:
* [Docker](https://docs.docker.com/get-docker/)
* [Docker Compose](https://docs.docker.com/compose/install/)

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone [https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git](https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git)
cd YOUR_REPO_NAME
