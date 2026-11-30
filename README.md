# DevOps Capstone Project

**Project Description**

This project demonstrates an end-to-end DevOps CI/CD pipeline using Jenkins, Docker and AWS EC2. It automates application testing, Docker image creation and deployment.

**Tech Stack**

- Python – Application development
- GitHub – Code management
- Jenkins – CI/CD automation
- Docker – Containerization
- Docker Hub – Image storage
- AWS EC2 – Application hosting
- Prometheus and Grafana – Monitoring
- Bash and Cron – Backup automation

**Setup Instructions**

1. Clone the repository

bash
git clone https://github.com/bhuvaneshwarirs/devops-capstone-project.git
cd devops-capstone-project


2. Install dependencies

bash
pip install -r requirements.txt

3. Run the application

bash
python app.py
Open http://localhost:5000 in your browser.

4. Run using Docker

bash
docker build -t devops-capstone-project .
docker run -d -p 5000:5000 devops-capstone-project


**CI/CD Flow**

Code is pushed to GitHub, which triggers Jenkins through a webhook. Jenkins tests the application, builds a Docker image, pushes it to Docker Hub and deploys it on AWS EC2.
Prometheus and Grafana are used for monitoring, while Bash and Cron handle automatic log backups.
