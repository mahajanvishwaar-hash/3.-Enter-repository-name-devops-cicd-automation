
# End-to-End DevOps CI/CD Pipeline Automation

An end-to-end CI/CD project that automates the testing and deployment of a Python Flask application using Jenkins, Ansible, Gunicorn, and Nginx.

The project demonstrates how source code can be checked out from GitHub, tested automatically, deployed to an Ubuntu server, and verified through an HTTP health check.

## Project Overview

The pipeline performs five stages:

1. Checkout: Retrieves the source code from GitHub.
2. Install Dependencies: Creates a Python virtual environment and installs dependencies.
3. Run Tests: Executes automated unit tests using Python unittest.
4. Deploy with Ansible: Deploys the Flask application and configures Gunicorn and Nginx.
5. Health Check: Sends an HTTP request to verify that the deployed application is responding.

## Architecture

Developer
   |
   | Pushes code
   v
GitHub Repository
   |
   | Jenkins checkout
   v
Jenkins CI/CD Pipeline
   |
   +--> Install Python Dependencies
   |
   +--> Run Unit Tests
   |
   +--> Ansible Deployment
             |
             v
       Ubuntu Server
             |
             v
       Gunicorn
       127.0.0.1:5000
             |
             v
          Flask App
             |
             v
       Nginx Reverse Proxy
          Port 80
             |
             v
       Application Health Check

## Technologies Used

- Linux: Ubuntu 22.04
- CI/CD: Jenkins
- Configuration Management: Ansible
- Application: Python and Flask
- Application Server: Gunicorn
- Web Server and Reverse Proxy: Nginx
- Automation: Bash, YAML, Groovy
- Testing: Python unittest
- Version Control: Git and GitHub
- Virtualization: Vagrant and VirtualBox
- Service Management: systemd

## Project Structure

devops-cicd-automation/
├── app/
│   ├── __init__.py
│   └── app.py
├── tests/
│   └── test_app.py
├── ansible/
│   ├── inventory/
│   │   └── hosts
│   ├── playbooks/
│   │   └── deploy.yml
│   └── templates/
│       └── nginx.conf.j2
├── Jenkinsfile
├── requirements.txt
├── .gitignore
└── README.md

## Application Endpoints

| Endpoint | Purpose |
|---|---|
| / | Returns application information |
| /health | Returns application health status |

Example health-check response:

{
  "status": "healthy"
}

## CI/CD Pipeline Details

### 1. Checkout

Jenkins retrieves the project source code from the configured GitHub repository.

### 2. Install Dependencies

Jenkins creates a Python virtual environment and installs packages from requirements.txt.

### 3. Run Tests

Python unittest runs the automated application tests. Deployment proceeds only if the tests pass.

### 4. Deploy with Ansible

Ansible automates deployment by:

- Creating the application directory under /opt.
- Copying the Flask application and requirements.
- Creating a Python virtual environment.
- Installing Python dependencies.
- Creating and managing the Gunicorn systemd service.
- Deploying the Nginx reverse-proxy configuration.
- Validating the Nginx configuration.

### 5. Health Check

Jenkins uses curl to request the application's /health endpoint. The pipeline fails if the HTTP request returns an unsuccessful status.

## Running Tests Locally

From the project directory, run:

    python3 -m venv .venv
    .venv/bin/python -m pip install -r requirements.txt
    .venv/bin/python -m unittest discover -s tests -v

## Deployment Details

Ansible deploys the application to:

    /opt/devops-cicd-automation

Gunicorn runs as a systemd service named:

    devops-cicd

Gunicorn listens locally on:

    127.0.0.1:5000

Nginx listens on port 80 and forwards requests to Gunicorn.

## Local Lab Access

For the Vagrant port mappings used in this development environment:

- Application: http://localhost:8081/
- Application health: http://localhost:8081/health
- Jenkins: http://localhost:8082/

These are local lab URLs, not public deployment addresses.

## Prerequisites

The lab environment uses:

- Ubuntu 22.04
- Python 3
- Git
- Ansible
- Jenkins
- Nginx
- Vagrant and VirtualBox

The deployment playbook and Jenkins pipeline assume these tools and the required permissions are configured on the Ubuntu lab machine.

## Learning Outcomes

This project provided practical experience with:

- Building a multi-stage Jenkins pipeline.
- Integrating Jenkins with GitHub.
- Writing and executing Python unit tests.
- Automating deployment with Ansible.
- Managing Linux services with systemd.
- Configuring Nginx as a reverse proxy.
- Deploying Flask applications with Gunicorn.
- Performing application health checks.
- Troubleshooting Linux and CI/CD pipeline failures.

## Author

Vishwa Mahajan

GitHub: https://github.com/mahajanvishwaar-hash

## Project Screenshots

### Jenkins Pipeline and Tests
![Jenkins Pipeline and Tests](docs/screenshots/jenkins-pipeline-and-tests.png)

### Ansible Deployment
![Ansible Deployment](docs/screenshots/jenkins-ansible-deployment.png)

### Health Check and Successful Build
![Health Check and Successful Build](docs/screenshots/jenkins-health-check-success.png)
