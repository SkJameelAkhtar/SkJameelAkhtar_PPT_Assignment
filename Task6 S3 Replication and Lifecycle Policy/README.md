## Task 6: S3 Replication and Lifecycle Policy

### Implementation Summary

* Enabled **Versioning** on both source and destination buckets to support replication.
* Verified successful replication by uploading a test object to the source bucket and confirming its presence in the destination bucket.
* Created a **Lifecycle Policy** to transition objects to a lower-cost storage class (e.g., Standard-IA/Glacier) after a defined period.