                                              # AWS Cloud Operations & Incident Management Lab

## Project Overview
A hands-on AWS project demonstrating cloud infrastructure setup, Linux server administration, monitoring, logging, alerting, and incident recovery.

## AWS Environment
- Cloud Provider: Amazon Web Services (AWS)
- Region: Asia Pacific (Sydney)
- Operating System: Amazon Linux 2023
- EC2 Instance: t3.micro
- Web Server: Nginx

## AWS Services Used
- Amazon EC2
- Amazon VPC
- Security Groups
- AWS IAM
- AWS Systems Manager Session Manager
- Amazon CloudWatch
- Amazon SNS


## AWS Architecture

```mermaid
flowchart TD
A[Administrator] --> B[AWS Systems Manager Session Manager]
B --> C[Amazon EC2 - Amazon Linux 2023]
D[Internet] --> E[Internet Gateway]
E --> C
C --> F[Nginx Web Server]
C --> G[CloudWatch Agent]
G --> H[CloudWatch Metrics]
G --> I[CloudWatch Logs]
H --> J[CloudWatch Dashboard]
H --> K[CPU Utilization Alarm]
K --> L[Amazon SNS]
L --> M[Email Subscriber]
```

### Architecture Explanation

- EC2 hosts the Nginx web server.
- Session Manager provides administrative access.
- CloudWatch Agent collects memory, disk and Nginx log data.
- CloudWatch monitors EC2 CPU and network metrics.
- CloudWatch Dashboard displays monitoring information.
- CPU alarm is connected to an SNS topic for email notifications.

## Implementation Workflow

### Phase 1: Infrastructure Setup
- Created a custom VPC and public subnet.
- Configured Internet Gateway and Security Group.
- Launched an Amazon Linux 2023 EC2 instance.
- Configured IAM permissions and Session Manager access.

### Phase 2: Web Server Setup
- Installed Nginx on the EC2 instance.
- Hosted a custom HTML website.
- Verified successful HTTP responses.

### Phase 3: Monitoring Setup
- Installed and configured CloudWatch Agent.
- Collected memory and disk utilization metrics.
- Monitored EC2 CPU and network metrics.
- Created a CloudWatch monitoring dashboard.

### Phase 4: Logging and Alerting
- Configured Nginx access and error log collection.
- Sent Nginx logs to CloudWatch Logs.
- Created a CPU utilization alarm.
- Configured an SNS topic and confirmed its email subscription.

### Phase 5: Incident Simulation
- Deliberately stopped the Nginx service.
- Checked the service status.
- Restarted Nginx to restore service.
- Verified successful HTTP responses and CloudWatch log delivery.

## Technical Skills Demonstrated

### AWS
- Amazon EC2
- Amazon VPC and Subnets
- Internet Gateway and Security Groups
- AWS IAM
- AWS Systems Manager Session Manager
- Amazon CloudWatch Metrics and Dashboards
- CloudWatch Logs and Alarms
- Amazon SNS

### Linux Administration
- Amazon Linux 2023
- Linux command-line operations
- Service management using systemctl
- Nginx installation and troubleshooting
- Log file inspection

### Monitoring and Troubleshooting
- CPU, memory and disk monitoring
- Network metrics monitoring
- Centralized log collection
- Basic incident investigation and recovery

### Version Control
- Git fundamentals
- GitHub repository management
- Markdown documentation
## Implemented Features

### Infrastructure
- Created a custom VPC and public subnet.
- Configured an Internet Gateway and Security Group.
- Launched an EC2 Linux server.
- Configured IAM permissions and Session Manager access.

### Linux Administration
- Installed and configured Nginx.
- Hosted a custom HTML website.
- Managed Linux services and log files.

### Monitoring and Alerting
- Configured CloudWatch Agent.
- Collected memory and disk metrics.
- Monitored EC2 CPU and network metrics.
- Created a CloudWatch dashboard.
- Configured a high CPU alarm.
- Created an SNS topic and confirmed its email subscription; end-to-end notification delivery is not yet verified.

### Centralized Logging
- Configured Nginx access and error log collection.
- Sent Nginx logs to CloudWatch Logs.

### Incident Management
- Simulated an Nginx service failure.
- Observed Nginx in an inactive state during the controlled test.
- Investigated the service status.
- Restored Nginx.
- Verified successful HTTP responses and CloudWatch log delivery.


## Verification and Testing

| Component | Verification Status |
|---|---|
| EC2 instance | Running and accessible through Session Manager |
| Nginx | Service recovery verified |
| HTTP response | Successful HTTP 200 response verified |
| CloudWatch memory metrics | Data points verified |
| CloudWatch disk metrics | Data points verified |
| CloudWatch CPU and network metrics | Dashboard configured |
| CloudWatch Logs | Nginx log delivery verified |
| CloudWatch dashboard | Created with four widgets |
| CPU alarm | Created; alarm triggering not yet tested |
| SNS subscription | Email subscription confirmed |
| SNS delivery | End-to-end notification not yet verified |

## Known Limitations and Future Improvements

- Test the CPU alarm and verify its notification workflow.
- Verify actual SNS email delivery.
- Check CloudTrail Event History for management events.
- Add screenshots as implementation evidence.
- Improve automation with tested Bash scripts.
- Complete final AWS cost review and resource cleanup.

## Project Goals

- Practise AWS Cloud Operations.
- Develop Linux troubleshooting skills.
- Understand monitoring and alerting.
- Gain practical incident response experience.

## Project Status
Core infrastructure, monitoring, logging, and incident simulation completed.

## Author
AWS Cloud Operations Lab - Hands-on Learning Project


## Project Screenshots

### 1. EC2 Instance
![EC2 Instance](screenshots/01-ec2-instance.jpg)

### 2. VPC Infrastructure
![VPC Infrastructure](screenshots/02-vpc-infrastructure.jpg)

### 3. Session Manager
![Session Manager](screenshots/03-session-manager.jpg)

### 4. CloudWatch Monitoring Dashboard
![CloudWatch Dashboard](screenshots/04-cloudwatch-dashboard.jpg)

### 5. CloudWatch Metrics
![CloudWatch Metrics](screenshots/05-cloudwatch-metrics.jpg)

### 6. CloudWatch Logs
![CloudWatch Logs](screenshots/06-cloudwatch-logs.jpg)

### 7. CPU Alarm and SNS
![CPU Alarm and SNS](screenshots/07-cpu-alarm-sns.jpg)

### 8. Incident Recovery
![Incident Recovery](screenshots/08-incident-recovery.jpg)
