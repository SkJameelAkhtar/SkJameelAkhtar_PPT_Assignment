## Task 10: VPC 3-Tier Architecture

### Implementation Summary

* Configured **Public Subnet** (Web Tier) and **Private Subnets** (Application & Database Tiers) across availability zones.
* Attached an **Internet Gateway (IGW)** to enable internet access for public resources and configured route tables accordingly.
* Deployed a **NAT Gateway** to allow outbound internet access for instances in private subnets while keeping them inaccessible from the public internet.
* Configured **Network ACLs (NACLs)** and Security Groups to control inbound and outbound traffic between tiers.
* Established secure **SSH tunneling (Bastion Host method)** to access private instances and captured three architectural screenshots along with this README as proof of completion.
