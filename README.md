# Microservices-Deployment-with-Jenkins-Docker-on-AWS
Microservices Deployment with Jenkins &amp; Docker on AWS.
---------------------------------------------------------------------------------
 Hands-On DevOps Project | Microservices Deployment with Jenkins & Docker on AWS
I'm excited to share my recent hands-on practice project in the DevOps domain!
🔧 Project Overview:
 I launched two EC2 instances on AWS to implement a microservices-based application deployment:
🖥️ On the first EC2 instance, I configured Jenkins to create a fully automated CI/CD pipeline, which pulled code from GitHub, built Docker images, and deployed three microservices (movie-app, bus-app, and bank-app) using Docker containers.
🖥️ On the second EC2 instance, I deployed a Cycle Application using Docker, demonstrating containerization on a separate production-like server.
📌 Key Docker Commands Used:
bash
# Build Docker images
docker build -t image-name .
# Run containers
docker run -d -p host-port:container-port --name container-name image-name
# View running containers and images
docker ps
docker ps -a
docker images
This project gave me real-world experience in:
 ✅ Jenkins pipeline setup
 ✅ Docker image building & container deployment
 ✅ Multi-service architecture & EC2 configuration
🙏 A big thank you to Mustafa Sir for his excellent guidance and the special add-on session that made this hands-on learning even more impactful!hashtag#DevOps hashtag#AWS hashtag#Jenkins hashtag#Docker hashtag#Microservices hashtag#CICD hashtag#EC2 hashtag#HandsonProject hashtag#Thankful Mustafa Shaik Frontlines EduTech (FLM)
