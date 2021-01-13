# How To Deploy a Remote Desktop Gateway with Free and Auto-Renewing SSL Certificate on AWS Using Terraform

### Introduction
The Remote Desktop Gateway (RD Gateway) is a component of Microsoft [Remote Desktop Services](https://docs.microsoft.com/en-us/windows-server/remote/remote-desktop-services/rds-plan-access-from-anywhere) (RDS) platform that allows end users to connect to internal network resources securely from outside the corporate firewall.

If you are an AWS Cloud administrator managing multiple Windows workloads, the RD Gateway allows you to establish secure, encrypted connections with your Windows-based [EC2 instances](https://aws.amazon.com/ec2) using RDP over HTTPS without needing a virtual private network (VPN).
## Prerequisites