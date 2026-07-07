# DevOps Pipeline Python

This repository contains a sample end-to-end DevOps pipeline for a Python Django application. It demonstrates infrastructure provisioning, containerization, configuration management, and deployment automation using tools such as Terraform, Docker, Ansible, Jenkins, and Kubernetes.

## Project Overview

The project includes:
- A Django-based Python application under the Python directory
- Docker and Docker Compose setup for local containerized development
- Ansible playbooks for automation
- Terraform code for provisioning infrastructure
- Kubernetes manifests for deployment
- Jenkins pipeline definitions for CI/CD automation

## Repository Structure

- Jenkins/: Jenkins pipeline configurations
- Python/: Django app, Docker setup, and Ansible playbooks
- k8s/: Kubernetes deployment manifests
- terraform/: Infrastructure as Code with Terraform
- install.sh: Environment setup script for required tools

## Prerequisites

Make sure the following tools are available:
- Python 3.8+
- Docker and Docker Compose
- Ansible
- Terraform
- Jenkins
- kubectl and a Kubernetes cluster (or Minikube)

## Quick Start

1. Clone the repository
2. Review the configuration files in the relevant directories
3. Run the setup script if needed:
   ```bash
   bash install.sh
   ```
4. Build and run the Django application with Docker Compose:
   ```bash
   cd Python
   docker-compose up --build
   ```
5. Access the application in your browser

## CI/CD Flow

The Jenkins pipelines in this repository can be used to automate:
- Build and test the application
- Container image creation
- Deployment to Kubernetes or cloud infrastructure
- Infrastructure provisioning with Terraform

## Notes

This project is intended as a learning and demonstration repository for building a complete DevOps pipeline from development to deployment.
