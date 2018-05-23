# Create Instance

1. Create an Amazon Web Services account
2. Navigate to Amazon EC2 under Products list
3. Click on Launch Instance
4. Choose the OS. (Ubuntu Server)
5. Choose Instance Type. (t2.micro for free tier)
6. Review instance configuration including location of server.
7. Launch the instance.

# Manage Security Groups

1. On the EC2 dashboard navigate to Network & Security > Security Groups
2. A default security group should exist for the instance you just created.
3. Edit the security group's inbound traffic to allow port 22 connections from anywhere.
4. Server should now allow SSH connections.
5. Click the Connect button above your instance to view SSH instructions.

# Add IAM Users

1. Under Services at the top navigate to Security, Identity & Compliance > IAM
2. Click on Users > Add User
3. Enter the username of the User and enable the settings the user should have including reset password on next sign-in
4. Give the permissions to the User that are needed. (Administrator Access and EC2 Full Access)
5. Review the users and notify the users via email.
6. The created Users will now have access to the instance.

### [EC2 Getting Started](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html)