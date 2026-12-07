# AWS Cloud Operations Lab – Architecture

## 1. Overview

This project uses AWS infrastructure to practise cloud operations, Linux administration, monitoring, centralized logging, and incident recovery.

## 2. Architecture Components

- Amazon VPC: Provides network isolation for the lab.
- Public Subnet: Hosts the EC2 instance.
- Internet Gateway: Provides internet connectivity to the public subnet.
- Amazon EC2: Runs Amazon Linux 2023.
- AWS Systems Manager Session Manager: Provides administrative access to EC2.
- Nginx: Hosts the test web server.
- CloudWatch Agent: Collects memory, disk, and Nginx log data.
- Amazon CloudWatch: Monitors metrics, logs, dashboards, and alarms.
- Amazon SNS: Provides an email notification endpoint for the CPU alarm.

## 3. Monitoring and Logging

CloudWatch receives system metrics and Nginx logs from the EC2 instance.

The monitoring dashboard displays CPU, network, memory, and disk metrics.

A CPU utilization alarm is configured and connected to an SNS topic. End-to-end notification delivery has not yet been verified.

## 4. Administrative Access

AWS Systems Manager Session Manager is used to access the EC2 instance without requiring an inbound SSH connection.

## 5. Project Scope

This architecture is a controlled learning environment, not a production deployment.
