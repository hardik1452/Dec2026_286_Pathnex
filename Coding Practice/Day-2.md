Day 02 - Services & Tags

🔹Ansible - Install & Enable Nginx
-   name: Install and start Nginx or Pathnex
    hosts: all
    become: yes


    tasks:
        - name: Install nginx
          yum:
            name: nginx
            state: present


        - name: Enable nginx
          services:
            name: nginx
            state: started
            enabled: yes




🔹 Terraform - EC2 with tags (r5.2xlarge)
provider "aws"{
    region = "us-east-1"
}

resource "aws_instance" "HardikEC2" {
        ami = "ami-s0dfi0sisb012nt4"
        instance_type = "r5.2xlarge"

        tags = {
            Name = "Hardik-Server"
            Environment = "Training"
            Owner = "HardikLeaner"
            }
        }


# Kubernetes - Deployment with 2 Replicas
apiVersion: apps/v1
kind: Deployment
metadata:
    name: pathnex-deployment
spec:
    replicas: 2
    selector:
        matchLabels:
            app: pathnex-app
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



🔹Shell Script - Disk Usage
#!/bin/bash
df -h

🔹Docker
#Docker Images & Containers
docker pull ubuntu
docker images
docker ps -a

#docker file
FROM ubuntu:22.04
RUN apt update
CMD ["echo","Hello Hardik"]

