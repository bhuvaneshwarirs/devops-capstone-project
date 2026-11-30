# devops-capstone-project
End-to-end DevOps CI/CD pipeline using Jenkins, Docker and AWS.

**Tools Used**
Python – Application development
GitHub – Code management
Jenkins – Build and deployment automation
Docker – Containerization
Docker Hub – Store Docker images
AWS EC2 – Host the application
Prometheus and Grafana – Monitoring
Bash and Cron – Backup automation

**How to Run**
Install the required packages:
pip install -r requirements.txt

**Run the application**
python app.py
Open http://localhost:5000 in your browser.

**CI/CD Flow**
Code is pushed to GitHub. Jenkins will build and test the application, create a Docker image, push it to Docker Hub and deploy it on AWS EC2.

**Monitoring and Backup**
Prometheus and Grafana will be used for monitoring. Bash scripts and Cron will be used for automatic backups.

Automatic webhook testing.
