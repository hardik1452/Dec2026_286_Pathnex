Day 04 - Basic CI/CD Concepts with Jenkins & Gitlab

🔹Jenkinsfile - Basic CI Pipeline
pipeline{
    agent any
    stages {
    stage('Build'){
        steps {
            echo 'Building Project'
            }
        }
        stage('Test'){
            steps{
                echo 'Running Tests'
            }
        }
        stage('Deploy'){
            steps{
                echo 'Deploying application'
            }
        }
    }
}

🔹Gitlab CI/CD - Basic Pipeline
stages:
    - build
    - test
    - deploy

build:
    stage: build
    script:
        - echo "Building project"

test:
    stage: test
    script:
        - echo "Running Tests"

deploy:
    stage: deploy
    script:
        - echo "Deploying application"


🔹Ansible - Install and configure Nginx
- name: Install and configure Nginx
  hosts: all
  become: yes
  tasks:
    - name: Install nginx
      yum: 
        name: nginx
        state: present
    - name: Configure nginx
      template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
    - name: Start nginx service
      service:
        name: nginx
        state: started
        enabled: yes


🔹Terraform - EC2 with Security Group
resource "aws_security_group" "example" {
    name    =   "example_security_group"
    description = "Allow SSH and HTTP"
    ingress {
        form_port = 22
        to_port = 22
        protocol = "tcp"
        cidr_blocks = ["0.0.0.0/0"]
    }

    ingress {
        from_port = 0
        to_port = 
        protocol = "-1"
        cidr_blocks = ["0.0.0.0/0"]
    }
}


🔹 Docker
# Apache Container
FROM ubuntu:22.04
RUN apt update && apt install apache2 -y
RUN echo "Hello Hardik" > /var/www/html/index.html
CMD ["apachectl1", "-D", "FOREGROUND"]

# Bash Real Path
/var/www/html

