## Task 14: CloudWatch Alarm (70% CPU → Auto Stop + Email)

### Implementation Summary

* Created a new **CloudWatch Alarm** for an EC2 instance, setting the metric to **CPU Utilization ≥ 70%**.
* Configured the alarm to trigger an automated **EC2 Stop** action when the threshold is breached.
* Integrated email notifications using Amazon Simple Notification Service to receive alerts.
* Verified alarm configuration, threshold conditions, and action settings from the dashboard.
