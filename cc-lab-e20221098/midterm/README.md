# Midterm Practical Exam — Variant 6 (Multi-AZ Shared Web Cluster on Amazon EFS)

- **Student name: Cheang Seyha** 
- **Student ID: e20221098** 
- **Learner Lab user name: voclabs/user5758670=CHEANG_SEYHA_2**
- **Date completed: 3 December 2026**

## 1. Custom Multi-AZ VPC, DNS Hostnames & Subnets
![VPC DNS and 2 AZ subnets](images/01-vpc-subnets-dns.png)

## 2. 3-Layer Security Group Chaining (alb-sg -> web-sg -> efs-sg)
![Web-SG and EFS-SG strict rules](images/02-sg-chain-web-efs.png)

## 3. Regional EFS & Dual-AZ Mount Targets
![EFS mount targets in AZ A and AZ B](images/03-efs-mount-targets.png)

## 4. Multi-AZ EC2 Web Instances (AL2023)
![web-a and web-b running across AZs](images/04-ec2-instances-azs.png)

## 5. EFS Mount Proof & Cross-AZ Read (web-a -> web-b)
![df -hT and cat index.html on web-a and web-b](images/05-efs-mount-web-a-b.png)

## 6. ALB Target Group Health
![Both web-a and web-b Healthy in efs-tg](images/06-alb-targets-healthy.png)

## 7. ALB Shared Page — Version 1 (Authored on web-a)
![Browser v1 via ALB DNS](images/07-browser-alb-v1.png)

## 8. Live Cross-AZ Update — Version 2 (Appended on web-b)
![Browser v2 refreshed via ALB DNS](images/08-browser-alb-v2-live.png)

## Clean-Up Confirmation
- [ ] `efs-alb`, `efs-tg`, `web-a`, `web-b`, `midterm-efs` (both mount targets), `efs-sg`, `web-sg`, `alb-sg`, `efs-igw`, and `efs-vpc` deleted.