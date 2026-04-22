AWS EC2 Static Website Project

 Overview
This project demonstrates how to deploy a static website on an AWS EC2 instance using Apache.
The website is hosted on a Linux server and accessed via a public IP address.

---

 Live Demo
http://13.53.206.92

---

 Tech Stack
- AWS EC2 (Ubuntu)
- Apache Web Server
- Linux (Ubuntu)
- Git & GitHub

---

 Setup Process

### 1. Launch EC2 Instance
- Created Ubuntu EC2 instance on AWS
- Configured Security Group (allowed HTTP & SSH)

### 2. Connect to Server
ssh -i zulki.pem ubuntu@your-public-ip

### 3. Install Apache
sudo apt update sudo apt install apache2 -y

### 4. Deploy Website
cd /var/www/html sudo nano index.html

### 5. Push to GitHub
git init git add . git commit -m "Initial commit" git remote add origin git@github.com:zeechau491-maker/aws-ec2-static-website.git git push -u origin main

---

 Project Structure
aws-ec2-static-website/ │── index.html │── README.md

---

 What I Learned
- How to launch and manage EC2 instances
- SSH into a remote Linux server
- Install and configure Apache
- Host a live website on AWS
- Use Git and GitHub for version control
- Troubleshoot SSH and permission issues

---

Challenges Faced
- SSH key authentication issues
- GitHub public key errors
- File permission conflicts in /var/www/html

---

Future Improvements
- Add custom domain
- Enable HTTPS (SSL certificate)
- Automate deployment with CI/CD pipeline
- Improve frontend design with CSS

---

Author
zulqarnain
GitHub: https://github.com/zeechau491-maker
