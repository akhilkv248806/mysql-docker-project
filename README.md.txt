# 🚀 MySQL Docker DevOps Project

## 📌 Overview

This project demonstrates running MySQL using Docker and ensuring data persistence using Docker volumes.

## 🧱 What I Did

* Installed Docker on Windows
* Pulled MySQL image
* Created and ran MySQL container
* Connected using MySQL Workbench
* Created database and tables
* Implemented Docker volume for persistence

## 🔧 Commands Used

docker run --name mysql-dev -e MYSQL_ROOT_PASSWORD=root123 -p 3307:3306 -v mysql_data:/var/lib/mysql -d mysql:8

docker ps

docker rm -f mysql-dev

docker volume ls

## 💡 Key Learnings

* Basics of Docker containers
* Port mapping in Docker
* Managing databases in containers
* Data persistence using volumes

## 🎯 Outcome

Successfully deployed MySQL in Docker and ensured persistent data storage.
