# Incident 001: Nginx Service Interruption and Recovery

## 1. Overview

- Incident Type: Web server service interruption
- Service: Nginx
- Environment: Amazon Linux 2023 on AWS EC2
- Test Type: Controlled incident simulation
- Objective: Practise service troubleshooting and recovery

## 2. Incident Simulation

The Nginx service was deliberately stopped using:
```bash
sudo systemctl stop nginx
```
The service status was checked using:
```bash
sudo systemctl status nginx
```
The service was observed in an inactive state.

## 3. Recovery

Nginx was restarted using:
```bash
sudo systemctl start nginx
```
The service status was checked again.

A local HTTP request was tested using:
```bash
curl -I http://localhost
```
A successful HTTP 200 response was subsequently verified.

## 4. Logging Verification

Nginx access logs were collected in the following CloudWatch log group:

`/cloudops/nginx`

A successful HTTP 200 access-log entry was verified in CloudWatch Logs.

## 5. Result

The Nginx service was successfully restarted, and HTTP service availability was restored.

## 6. Learning Outcomes

- Practised Linux service management using `systemctl`.
- Investigated an inactive web server service.
- Tested local HTTP connectivity using `curl`.
- Verified Nginx access logs in CloudWatch.
- Practised basic incident recovery.

## 7. Important Note

This was a controlled learning exercise, not a production incident.
