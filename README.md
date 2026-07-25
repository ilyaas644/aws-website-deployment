# AWS Website Deployment Project

## What This Project Does
This project automates the deployment of a static website on AWS using Terraform, Ansible, and Docker. The entire infrastructure is defined in code, making it repeatable and consistent.

## Technologies Used
- **AWS EC2** - Cloud virtual machines
- **Terraform** - Infrastructure as Code
- **Ansible** - Configuration automation
- **Docker** - Containerization
- **Nginx** - Web server
- **Amazon Linux 2023** - Operating system

## Architecture
1. **Control Machine**: Manual EC2 instance running Terraform and Ansible
2. **Website Server**: Auto-created EC2 instance running Docker container
3. **Deployment**: Terraform creates infrastructure → Ansible configures → Docker runs website
![Architecture Diagram](images/diagram.png)


## Key Features
- Infrastructure as Code (IaC)
- Automated deployment
- Security best practices (SSH restricted to management server)
- Cost control with `terraform destroy`

## Team Members
- Ilyaas Mohamuud Faarah
- Osman Ali Isak
- Ibraahim Muxudiin Maxamed
- Shuceb Ali Ibraahim

## Project Files
- `terraform/` - Infrastructure code
- `ansible/` - Configuration automation
- `teacher-website/` - Website files and Dockerfile

## Lessons Learned
- Automation reduces manual errors
- Infrastructure as Code ensures consistent deployments
- Security groups are critical in cloud environments
- Containerization makes applications portable
