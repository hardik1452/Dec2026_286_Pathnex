# Day 03 - Ansible, Terraform & Kubernetes Basics

🔹Ansible - Install Apache and Start Service

- name: Install and Start Apache
  hosts: all
  become: yes
  tasks:
    - name: Install apache
      yum:
        name: httpd
        state: present


    - name: Start apache
      service:
        name: httpd
        state: started
        enabled: yes


🔹Terraform  - EC2 Instance(t3.medium)
provider "aws" {
    region = "us-east-1"
}

resource "aws_instance" "HardikEC2" {
    ami = "ami-30erghibw3"
    instance_type = "t3.medium"
    tags = {
        Name = "hardik-t3"
        }
}

🔹Kubernetes - Create a ReplicaSet with 3 Replicas
apiVersion: apps/v1
kind: ReplicaSet
metadata:
    name: hardik-replicaset
spec:
    replicas: 3
    selector:
        matchLabels:
            app: hardik-app
    template:
        metadata:
            labels:
                app: pathnex-app
        spec:
            containers:
                - name: app
                  image: nginx
                  ports:
                    - containerPort: 80

🔹Shell Script - User Info
#!/bin/bash
echo "Current User:$(whoami)"
echo "Current group: $(groups)"

🔹Docker
# Docker File for Nginx Web Server
FROM nginx:latest
COPY index.html /usr/share/nginx/html/index.html

# HTML
<h1>Hello Pathnex</h1>

# Bash
# Real Path
/user/share/nginx/html

# Bash
docker build -t hardik-nginx .
docker run -d -p 80:80 hardik-nginx
