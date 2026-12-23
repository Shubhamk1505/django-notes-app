# Django Notes App: Deployed on AWS EC2 with Docker

I deployed a three-container app (React/Django, MySQL and Nginx) on AWS EC2 using Docker Compose.

**Architecture:** Browser → Nginx (port 80) → Django/Gunicorn (port 8000) → MySQL

## What I did
- Launched an Ubuntu EC2 instance and set its security group rules
- Installed Docker and Docker Compose
- Ran Nginx, Django and MySQL as containers with Docker Compose
- Pinned the Python and MySQL image versions for repeatable builds

## Run it
```bash
docker compose up -d --build
```

## Screenshots
![EC2 instance](screenshots/1-ec2.png)
![Running containers](screenshots/2-containers.png)
![API response](screenshots/3-api.png)
![Notes app](screenshots/4-app.png)

## Credit
Original app by [LondheShubham153](https://github.com/LondheShubham153/django-notes-app). My work here is the AWS deployment.
