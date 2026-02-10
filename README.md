# **DevOps Project – AWS Infrastructure + Java Application Deployment**

This project demonstrates a real-world DevOps workflow where a Java Login Application is deployed on AWS infrastructure provisioned using Terraform.
It follows Infrastructure as Code (IaC) principles and uses modular Terraform design for scalability and reusability.

## **Project Overview**
**What this project does:**

* Provisions AWS infrastructure using Terraform

* Uses Terraform modules for clean architecture

* Deploys a Java-based Login Application

* Demonstrates DevOps best practices for cloud infrastructure

**Target Audience:**

* DevOps beginners

* Cloud & Infrastructure learners

* Internship / placement preparation (Codemagen, etc.)

## **Tech Stack**
**Infrastructure & DevOps**

* Terraform

* AWS (VPC, EC2, ALB, ASG, RDS)

* IAM & Security Groups

* Cloud Monitoring

**Application**

* Java

* Maven / Spring (Login Application)

* Git & GitHub

## **Repository Structure**
         DevOps-Project-01/
         │      
         ├── infrastructure/              # Terraform infrastructure code
         │   ├── main.tf                  # Root Terraform configuration
         │   ├── variables.tf             # Input variables
         │   ├── README.md                # Infrastructure documentation
         │   └── modules/                 # Reusable Terraform modules
         │       ├── vpc/                 # VPC, subnets, networking
         │       ├── alb/                 # Application Load Balancer
         │       ├── asg/                 # Auto Scaling Group
         │       ├── rds/                 # Database setup
         │       ├── security/            # Security groups & IAM
         │       └── monitoring/          # Monitoring & alerts
         │
         ├── Java-Login-App/              # Java application source
         │   ├── .gitignore
         │   └── HELP.md                  # App-related help/instructions
         │
         └── README.md                    # Main project documentation

## **Infrastructure Architecture**

The infrastructure is built using Terraform modules, ensuring:

* High availability

* Scalability

* Security

* Easy maintenance

**Components:**

* VPC – Custom network with public/private subnets

* ALB – Routes traffic to application instances

* ASG – Auto-scales EC2 instances

* RDS – Managed database service

* Security Module – Security groups & access rules

* Monitoring – Health checks and observability

## **Setup & Installation**
**Prerequisites**

Make sure you have:

* AWS Account

* Terraform installed

* AWS CLI configured

* Java & Maven installed

* Git


## **Infrastructure Deployment (Terraform)**
         cd infrastructure
         terraform init
         terraform plan
         terraform apply


This will:

* Create AWS infrastructure

* Deploy networking, compute, and database resources

## **Java Application Usage**

Navigate to the app folder:

         cd Java-Login-App


Build and run the application using Maven or your IDE.

The application will be accessible through the Application Load Balancer (ALB) DNS.

## **Security Considerations**

* Security Groups restrict inbound & outbound traffic

* Database is deployed in a private subnet

* Only ALB is publicly accessible

## **DevOps Best Practices Followed**

* Infrastructure as Code (IaC)

* Modular Terraform design

* Separation of app & infra

* Version control with Git

* Cloud-native scalability

## **Testing & Validation**

* Terraform plan validation

* EC2 health checks via ALB

* Application availability through browser

## **Future Improvements**

* Add CI/CD pipeline using Jenkins/GitHub Actions

* Dockerize Java application

* Kubernetes deployment

* Add logging with CloudWatch

* Add secrets management

## **Author**

**Rohit B G**

DevOps & Backend Enthusiast

