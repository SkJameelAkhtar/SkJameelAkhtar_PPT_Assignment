## Task 12: Website Down Alert using Lambda (Canary) + SNS

### Implementation Summary

* Created a **Canary** script to periodically send HTTP requests and validate the website response status.
* Configured failure conditions to trigger alerts when the website becomes unreachable or returns an error status code.
* Integrated alert notifications using Amazon Simple Notification Service to send email alerts.

