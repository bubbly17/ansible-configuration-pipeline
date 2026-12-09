# Ansible Configuration Pipeline

## Project Overview

This repository contains an automated server configuration pipeline built using Jenkins and Ansible.

The pipeline automates the configuration of AWS EC2 instances using Ansible playbooks.

It configures two servers:
- Jenkins Server
- Java Application Server

The goal of this project is to demonstrate configuration management, automation, and CI/CD integration using Ansible.

## Technologies Used

- AWS EC2
- AWS Systems Manager (SSM)
- Jenkins
- Ansible
- Git and GitHub
- Linux (Ubuntu)

## Pipeline Workflow

The Ansible configuration pipeline follows these steps:

1. Developer pushes Ansible code to GitHub.
2. Jenkins checks out the repository.
3. Jenkins verifies the required tools.
4. Ansible performs syntax checks on the playbooks.
5. Ansible tests connectivity with both EC2 instances using AWS Systems Manager.
6. Ansible executes the configuration playbooks.
7. Jenkins displays the build results.

The pipeline automates server configuration and helps ensure that both servers are configured consistently.

## Server Configuration

The pipeline uses Ansible playbooks to configure two AWS EC2 instances.

### Jenkins Server

- Installs Java 21.
- Installs Git.
- Installs Jenkins LTS.

### Java Application Server

- Installs Docker.
- Starts and enables the Docker service.
- Adds the SSM user to the Docker group.

### Remote Connection

The project uses AWS Systems Manager (SSM) as the Ansible connection method instead of requiring direct SSH access.

