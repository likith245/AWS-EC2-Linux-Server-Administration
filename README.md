# AWS-EC2-Linux-Server-Administration
Hands-on AWS infrastructure project demonstrating EC2 deployment, Linux administration, Apache web hosting, EBS storage management, security, OS patching, monitoring and incident troubleshooting.
# AWS EC2 Linux Server Administration

## Project Overview

This hands-on project demonstrates the deployment, configuration, security and administration of a Linux server within the Amazon Web Services (AWS) cloud environment.

The project simulates real-world cloud infrastructure administration tasks, including server provisioning, network security, web hosting, storage management, OS patching, monitoring and incident troubleshooting.

## Project Objectives

- Deploy and configure an Amazon EC2 Linux instance.
- Establish secure remote access using SSH.
- Configure AWS Security Groups and Linux firewall rules.
- Install and configure Apache HTTP Server.
- Provision and manage additional EBS storage.
- Configure persistent filesystem mounting.
- Perform operating system patching.
- Monitor system health and performance.
- Simulate and troubleshoot a service outage.

## Technologies Used

| Technology | Purpose |
|---|---|
| Amazon Web Services | Cloud infrastructure |
| Amazon EC2 | Virtual server deployment |
| Amazon Linux 2023 | Linux operating system |
| Amazon EBS | Block storage management |
| AWS Security Groups | Network security |
| Apache HTTP Server | Web hosting |
| SSH | Secure remote administration |
| Firewalld | Host-level security |
| XFS | Filesystem management |
| Amazon CloudWatch | Infrastructure monitoring |
| DNF | Package management and OS patching |

## Lab Environment

| Component | Configuration |
|---|---|
| AWS Region | Asia Pacific (Sydney) |
| Server Name | LINUX01 |
| Operating System | Amazon Linux 2023 |
| Instance Type | t3.micro |
| Root Volume | 10 GB gp3 |
| Data Volume | 5 GB gp3 |
| Mount Point | /data |
| Filesystem | XFS |
| Web Server | Apache |
| Network | Default VPC |

## Project Implementation

1. EC2 instance provisioning
2. SSH key pair configuration
3. AWS Security Group configuration
4. Linux remote administration
5. Operating system patching
6. Apache installation and configuration
7. Custom website deployment
8. Linux firewall configuration
9. EBS volume provisioning and attachment
10. XFS filesystem creation
11. Persistent mounting using /etc/fstab
12. Infrastructure monitoring
13. Incident simulation and troubleshooting
14. System validation and recovery

## Incident Troubleshooting

**Scenario:** Apache website became unavailable.

**Investigation:**
- Verified Apache service status.
- Checked listening network ports.
- Reviewed system and application logs.
- Validated Apache configuration.
- Tested local HTTP connectivity.

**Root Cause:** Apache service was stopped as part of a simulated incident.

**Resolution:** Restarted the Apache service and verified website availability.

## Project Outcomes

- Successfully deployed and administered an AWS Linux server.
- Configured secure SSH connectivity and network access.
- Hosted a custom website using Apache.
- Provisioned and configured persistent EBS storage.
- Performed Linux OS patching and system monitoring.
- Demonstrated incident troubleshooting and service recovery.

## Project Documentation

The documentation includes step-by-step implementation, Linux commands, configuration details, screenshots and validation results.

## Skills Demonstrated

- AWS Cloud Infrastructure Administration
- Linux System Administration
- Network Security
- Storage and Filesystem Management
- Web Server Administration
- OS Patching
- Infrastructure Monitoring
- Incident Management and Troubleshooting

## Conclusion

This project demonstrates practical experience in deploying, securing, administering and troubleshooting Linux infrastructure within AWS. It strengthens cloud infrastructure administration skills and demonstrates real-world system administration practices.

## Author

**Likith Umesh**

- [LinkedIn](https://www.linkedin.com/in/likithu/)
- [GitHub](https://github.com/likith245)

**Project Status:** Completed
