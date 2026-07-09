# AWS DevOps Engineer Internship Assignment

## Objective
Deploy a simple website on an AWS EC2 instance and document the complete process.

## AWS Services Used
- Amazon EC2
- Security Group
- Key Pair

## Tools and Technologies Used
- Ubuntu Linux
- Nginx Web Server
- HTML
- GitHub

## EC2 Setup Steps
1. Launched an Ubuntu EC2 instance.
2. Created a key pair for SSH access.
3. Created a Security Group.
4. Allowed port 22 for SSH.
5. Allowed port 80 for HTTP traffic.
6. Connected to EC2 using SSH / EC2 Instance Connect.

## Linux Commands Used

```bash
whoami
hostname
pwd
ls -la
sudo apt update
sudo apt upgrade -y
sudo apt install nginx -y
nginx -v
sudo systemctl status nginx
sudo systemctl restart nginx
df -h
free -m
ps aux | head
curl http://localhost
