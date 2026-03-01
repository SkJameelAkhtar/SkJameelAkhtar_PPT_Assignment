## Task 11: S3 Upload Email Notification (Lambda + SNS)

### Implementation Summary

* Created a function using AWS Lambda to process object upload events from the S3 bucket.
* Configured the S3 **ObjectCreated** event as a trigger to automatically invoke the Lambda function upon file upload.
* Integrated email notifications using Amazon Simple Notification Service and subscribed an email endpoint to the SNS topic.
