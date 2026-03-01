## Task 7: Create EFS and Connect to Multiple Ubuntu Instances

### Implementation Summary

* Created a new file system using Amazon Elastic File System.
* Configured mount targets within the appropriate VPC and security groups to allow NFS (port 2049) access.
* Launched multiple Ubuntu EC2 instances within the same VPC for testing shared storage.
* Installed NFS utilities on each instance and mounted the EFS file system using the provided mount command and verified the same.
