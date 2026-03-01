## Task 4: ASG and ELB in EC2

### Implementation Summary

* Created a **Launch Template** with the required AMI, instance type, and security group settings.
* Created an **Auto Scaling Group (ASG)** using the launch template and configured minimum, desired, and maximum instance capacity.
* Attached the ASG to an Application Load Balancer for distributing incoming traffic across multiple instances.
* Configured health checks and scaling policies based on CPU utilization to automatically scale instances.
* Verified load balancing by stressing cpu across instances.