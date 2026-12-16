# Wazuh Home SOC

## Overview

This project demonstrates the deployment of a Home Security Operations Center (SOC) using Wazuh and Docker.

## Architecture

Windows Host
│
├── Wazuh Manager
├── Wazuh Indexer
├── Wazuh Dashboard
└── Ubuntu Linux Agent

## Technologies

- Wazuh 4.9.2
- Docker Desktop
- Ubuntu 24.04
- GitHub
- PowerShell

## Key Activities

- Deployed Wazuh using Docker Compose
- Generated and configured SSL certificates
- Installed Linux Wazuh agent
- Connected Linux endpoint to Wazuh Manager
- Investigated deployment and agent issues
- Documented troubleshooting and remediation

## Project Outcome

Successfully deployed a working Home SOC with one active monitored Linux endpoint.

## Lessons Learned

- Docker troubleshooting
- Certificate management
- Agent enrollment
- Linux package dependencies
- SIEM deployment
