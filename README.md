# Docker Web Server Project (Task 1)

## Overview
This project demonstrates how to deploy a simple web server using Docker.  
An Nginx container is used to serve a custom HTML page.

---

## Project Objective
- Learn Docker containerization basics
- Deploy a web server inside a container
- Understand Docker image and container lifecycle
- Practice port mapping and container management

---

## Tools Used
- Docker
- Nginx
- Linux (Ubuntu)
- Git & GitHub

---

## Project Structure
- Dockerfile → Used to build custom Docker image
- index.html → Custom web page served by Nginx

---

## Steps Performed

### 1. Build Docker Image
```bash
docker build -t my-custom-nginx .
