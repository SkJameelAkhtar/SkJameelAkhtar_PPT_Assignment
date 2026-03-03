## TASK 25 — Multi-Region Highly Available Web Application (AWS)

### Implementation Summary

* Created a custom VPC (`10.0.0.0/16`) with two Public and two Private Subnets across different Availability Zones.
* Attached an **Internet Gateway** for public access and configured a **NAT Gateway** to enable secure outbound internet access for private instances.
* Launched EC2 instances in Private Subnets and configured Security Groups to allow traffic only from the Application Load Balancer.
* Uploaded static assets to Amazon S3 and referenced them in nginx default homepage to demonstrate fetch from S3.
* Created an **Application Load Balancer (ALB)** in Public Subnets and registered EC2 instances via a Target Group for traffic distribution.
* Configured an Auto Scaling Group (Min: 2, Desired: 2).
* Created a CPU utilization alarm (>70%) using Amazon CloudWatch.
* Successfully tested the application using the ALB DNS URL