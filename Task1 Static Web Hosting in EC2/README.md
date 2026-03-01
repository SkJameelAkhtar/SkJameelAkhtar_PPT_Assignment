## Task 1: Static Web Hosting in EC2 (Ubuntu + Nginx)

### Implementation Summary

* Logged in to the AWS Management Console and launched an Ubuntu EC2 instance with appropriate security group rules (HTTP & SSH enabled).
* Connected to the instance securely using SSH from the terminal.
* Installed **Nginx** on the Ubuntu server using **sudo** and verified its active status.
* Uploaded and configured a custom `index.html` file inside `/var/www/html/` to host a static website.
* Verified successful deployment by accessing the EC2 Public IP in a browser.
