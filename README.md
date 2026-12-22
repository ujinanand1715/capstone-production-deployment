# Task 04 Capstone: Production-Shaped Deployment & Operations Handover

## Overview
A production-ready, multi-AZ cloud architecture specification designed for operational handoff. Includes declarative Infrastructure as Code (Terraform), automated database backups, CloudWatch monitoring/alerts, and an incident response runbook.

## Repository Contents
- **`Task04_Capstone_Production_Deployment.pdf`**: Complete architecture diagram, backup/alerting SLAs, Terraform specification, and operations runbook.
- **`main.tf`**: Terraform Infrastructure as Code template provisioning Multi-AZ PostgreSQL RDS with 7-day automated backups, SNS critical alert topics, and CloudWatch 5xx alarms.

## How to Run (Terraform Deployment)
1. Ensure AWS CLI credentials are configured (`aws configure`) and Terraform (`>= 1.6.0`) is installed.
2. Initialize providers and modules:
   ```bash
   terraform init
