Day 12 — Scaling Applications and Automation

🔹 Ansible — Setup Auto-Scaling Group (ASG)
- name: Setup Auto Scaling Group
  hosts: all
  become: yes
  tasks:
    - name: Create Launch Configuration
      ec2_asg:
        name: hardik-asg
        region: us-east-1
        launch_config_name: hardik-launch-config
        min_size: 1
        max_size: 3
        desired_capacity: 2
        vpc_zone_identifier: subnet-12345678
🔹 Terraform — Create a Load Balancer with EC2 Instances
resource "aws_lb" "hardik_lb" {
  name               = "hardik-lb"
  internal           = false
  load_balancer_type = "application"
  security_groups   = [aws_security_group.allow_ssh_http.id]
  subnets           = [aws_subnet.public.id]
}

resource "aws_instance" "hardik_ec2" {
  ami           = "ami-0abcd1234abcd1234"
  instance_type = "t2.micro"
  security_groups = [aws_security_group.allow_ssh_http.name]
  tags = {
    Name = "Hardik-EC2"
  }
}

🔹 Kubernetes — Horizontal Pod Autoscaler (HPA) with Load Balancer
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hardik-web-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: hardik-web-app
  template:
    metadata:
      labels:
        app: hardik-web-app
    spec:
      containers:
        - name: web
          image: nginx
          ports:
            - containerPort: 80
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: hardik-web-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: hardik-web-app
  minReplicas: 1
  maxReplicas: 5
  targetCPUUtilizationPercentage: 80

🔹 Jenkinsfile — Implement Parallel Stages
pipeline {
    agent any
    stages {
        stage('Build & Test') {
            parallel {
                stage('Build') {
                    steps {
                        echo 'Building project...'
                    }
                }
                stage('Test') {
                    steps {
                        echo 'Running tests...'
                    }
                }
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying project...'
            }
        }
    }
}

🔹 GitLab CI/CD — Parallel Jobs for Build & Test

stages:
- build
  - test
  - deploy

build:
  stage: build
  script:
    - docker build -t hardik-web-app .

test:
  stage: test
  script:
    - docker run hardik-web-app npm test

deploy:
  stage: deploy
  script:
    - kubectl apply -f kubernetes/deployment.yaml


🔹 Docker
# Docker Volumes
FROM ubuntu
VOLUME ["/opt/hardik/data"]
CMD ["sleep", "1000"]

# Real Path
/opt/hardik/data

# Bash command
docker volume create hardik-volume
