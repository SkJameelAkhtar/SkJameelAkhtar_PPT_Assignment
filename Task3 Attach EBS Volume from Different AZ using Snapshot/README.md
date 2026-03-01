## Task 3: Attach EBS Volume from Different AZ using Snapshot

### Implementation Summary

* Created a snapshot of an existing EBS volume.
* Created a new EBS volume from the snapshot in a **different Availability Zone**.
* Attached the newly created volume to an EC2 instance running in the same target Availability Zone.
* Mounted the volume on the EC2 instance and verified data consistency from the original snapshot.