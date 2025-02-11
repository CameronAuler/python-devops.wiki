DevOps combines development and operations to automate and streamline software delivery. Python is widely used in Infrastructure as Code (IaC), CI/CD, Configuration Management, Monitoring, Containerization, and Security Automation.

## Table of Contents
- [Infrastructure as Code (*IaC*)](#infrastructure-as-code-iac)
  - [Popular IaC Tools](#popular-iac-tools)
  - [Python with Terraform (`python-terraform`)](#python-with-terraform-python-terraform)
- [CI/CD](#cicd)
  - [Popular CI/CD Tools](#popular-cicd-tools)
  - [Example GitHub Actions Workflow for Python CI/CD](#example-github-actions-workflow-for-python-cicd)
- [Configuration Management](#configuration-management)
  - [Popular Configuration Management Tools](#popular-configuration-management-tools)
  - [Ansible for Python App Deployment](#ansible-for-python-app-deployment)
- [Monitoring & Logging](#monitoring--logging)
  - [Popular Monitoring & Logging Tools](#popular-monitoring--logging-tools)
  - [Python `logging` Module](#python-logging-module)
- [Containerization & Orchestration](#containerization--orchestration)
  - [Popular Tools](#popular-tools)
  - [Python Dockerfile](#python-dockerfile)
- [Security Automation](#security-automation)
  - [Popular Security Automation Tools](#popular-security-automation-tools)
  - [Bandit for Security Analysis](#bandit-for-security-analysis)
- [DevOps Tools Use Cases](#devops-tools-use-cases)

# Infrastructure as Code (*IaC*)
IaC automates infrastructure provisioning (*servers, databases, networks*) using code. It replaces manual setup with declarative or imperative scripts.

### Popular IaC Tools
| Tool                | Description |
|--------------------|------------|
| **Terraform**       | Declarative tool for provisioning cloud resources (AWS, Azure, GCP). |
| **AWS CloudFormation** | Automates AWS infrastructure deployment using YAML/JSON templates. |
| **Ansible**         | Automates server configurations, package installations, and cloud deployments. |

### Python with Terraform (`python-terraform`)
Use cases: Automating cloud infrastructure setup (e.g., AWS EC2, S3, databases).
```
from python_terraform import Terraform

tf = Terraform()
tf.init()  # Initialize Terraform
tf.apply(skip_plan=True)  # Apply Terraform configuration
```

# CI/CD
- CI (Continuous Integration): Automates code testing and merging.
- CD (Continuous Deployment/Delivery): Automates deployment to staging or production.

### Popular CI/CD Tools
| Tool              | Description |
|------------------|------------|
| **GitHub Actions** | Automates testing and deployments directly from GitHub. |
| **Jenkins**       | Open-source CI/CD tool for automating builds and deployments. |
| **GitLab CI/CD**  | Built-in CI/CD system for GitLab repositories. |

### Example GitHub Actions Workflow for Python CI/CD
Use cases: Automating code testing and deployment.

`.github/workflows/ci.yml`:
```
name: Python CI/CD Pipeline

on: [push]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v2

      - name: Set Up Python
        uses: actions/setup-python@v4
        with:
          python-version: "3.10"

      - name: Install Dependencies
        run: pip install -r requirements.txt

      - name: Run Tests
        run: pytest
```

# Configuration Management
Manages software, settings, and dependencies across multiple servers. Ensures consistent and reproducible environments.

### Popular Configuration Management Tools
| Tool         | Description |
|-------------|------------|
| **Ansible**  | Automates package installation, server configurations, and deployments. |
| **Chef**     | Configuration management tool using **"recipes"**. |
| **SaltStack** | Used for remote execution and system state management. |

### Ansible for Python App Deployment
Use case: Automating server configurations and deployments.

Ansible Playbook `deploy.yml`:
```
- hosts: web_servers
  tasks:
    - name: Install Python
      apt:
        name: python3
        state: present
    - name: Deploy Application
      copy:
        src: app.py
        dest: /var/www/app.py
```

# Monitoring & Logging
Monitoring tracks server health, resource usage, and application performance. Logging stores error messages, events, and audit logs.

### Popular Monitoring & Logging Tools
| Tool                  | Description |
|----------------------|------------|
| **Prometheus**       | Open-source **metrics monitoring** for servers and applications. |
| **Grafana**          | Visualizes Prometheus metrics on dashboards. |
| **ELK Stack (Elasticsearch, Logstash, Kibana)** | Centralized logging and analytics system. |

### Python `logging` Module
Use cases: Tracking errors and system activity.
```
import logging

logging.basicConfig(filename="app.log", level=logging.INFO)
logging.info("Application started")
```

# Containerization & Orchestration
Containers package applications and dependencies into lightweight, portable environments. Orchestration automates the deployment and scaling of multiple containers.

### Popular Tools
| Tool                | Description |
|--------------------|------------|
| **Docker**         | Packages applications into containers for portability. |
| **Kubernetes**     | Manages and scales containers across multiple servers. |
| **Docker Compose** | Simplifies multi-container applications using YAML. |

### Python Dockerfile
Use case: Packaging Python applications for deployment.

Dockerfile:
```
FROM python:3.10
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "app.py"]
```

# Security Automation
Automates security scans, vulnerability detection, and compliance checks. Prevents misconfigurations, weak credentials, and security threats.

### Popular Security Automation Tools
| Tool        | Description |
|------------|------------|
| **Bandit**  | Static code analysis for Python security issues. |
| **Trivy**   | Scans Docker images for vulnerabilities. |
| **Vault**   | Manages secrets and access credentials securely. |

### Bandit for Security Analysis
Use case: Detecting security vulnerabilities in Python code.
```
pip install bandit
bandit -r my_project/
```

# DevOps Tools Use Cases
| Category               | Recommended Tools |
|-----------------------|------------------|
| **Infrastructure as Code (IaC)** | Terraform, Ansible |
| **CI/CD** | GitHub Actions, Jenkins, GitLab CI/CD |
| **Configuration Management** | Ansible, Chef, SaltStack |
| **Monitoring & Logging** | Prometheus, Grafana, ELK Stack |
| **Containerization & Orchestration** | Docker, Kubernetes, Docker Compose |
| **Security Automation** | Bandit, Trivy, Vault |
