# 🐳 Docker Multi-Container Practice Project

## 📌 Project Overview

This project demonstrates a simple multi-container setup using Docker
and Docker Compose.\
It includes a web server and a PostgreSQL database connected through a
custom Docker network with persistent storage.

------------------------------------------------------------------------

## 🧱 Tech Stack

-   Docker
-   Docker Compose
-   PostgreSQL (15-alpine)
-   Nginx (1.25-alpine)

------------------------------------------------------------------------

## 🚀 What This Project Includes

-   PostgreSQL database container with named volume persistence
-   Nginx web server container
-   Custom bridge network for container communication
-   Environment variables configuration
-   Bind mount to replace default Nginx page
-   Docker Compose orchestration

------------------------------------------------------------------------

## 🎯 Key Concepts Practiced

-   Images vs Containers
-   Named Volumes vs Bind Mounts
-   Container Networking
-   Environment Variables
-   Service Orchestration with Docker Compose
-   Container Scaling (Bonus)

------------------------------------------------------------------------

## 🧠 Learning Outcome

After completing this project, you should understand how to: - Deploy
multiple services together - Persist database data - Connect containers
via service names - Structure a clean Docker Compose setup
