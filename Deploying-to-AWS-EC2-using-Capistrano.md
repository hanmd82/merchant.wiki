## Summary
This guide walks through the process of creating a cloud server using Amazon Web Services free-tier, configuring it to run as a deployment server (instead of Heroku) and setting up a deployment workflow using [Capistrano](http://capistranorb.com/#)

### 1. Create and login to a new EC2 instance

- Create an AWS account (you will be eligible for one year free-tier). Navigate to the EC2 Dashboard in Singapore region

    ![aws_capistrano1](https://cloud.githubusercontent.com/assets/761959/13194873/47b7c62c-d7db-11e5-82a7-62c2f49d163e.png)

- Click on 'Launch Instance' and select **Amazon Linux AMI 2015.09.2 (HVM), SSD Volume Type - ami-0103cd62**

    ![aws_capistrano2](https://cloud.githubusercontent.com/assets/761959/13194889/adacb690-d7db-11e5-887f-2891ceaf0359.png)

- Select **General purpose: t2.micro** and click 'Review and Launch'

    ![aws_capistrano3](https://cloud.githubusercontent.com/assets/761959/13194895/e9ec1ad8-d7db-11e5-860a-9e700c418bf9.png)

- At the review page, click 'Launch'

    ![aws_capistrano4](https://cloud.githubusercontent.com/assets/761959/13194903/37dce1c8-d7dc-11e5-83d0-f091fc8b450e.png)

- Associate a key pair to this EC2 instance to enable secure remote login:

    ![aws_capistrano5](https://cloud.githubusercontent.com/assets/761959/13194913/75846744-d7dc-11e5-9743-112ab392b2b6.png)

    - Select **Create a new key pair**, enter a name for the key pair and click 'Download key pair'
    - A file (e.g. **md_merchant.pem**) will be downloaded into your Downloads directory. This is an SSH private key that ensures that only this machine can remote login to this EC2 instance via SSH
    - Store this file securely - it can only be downloaded once for this EC2 instance, and cannot be retrieved from AWS if lost. You can move the file to your local machine's SSH directory via the Terminal command `mv ~/Downloads/md_merchant.pem ~/.ssh/`

- In the AWS page, click 'Launch Instances'. In the post-launch page, click on your instance to view it in the AWS EC2 console

    ![aws_capistrano6](https://cloud.githubusercontent.com/assets/761959/13194957/de48915e-d7de-11e5-852b-c538a97616e8.png)

- After a short initialization time (about 30 seconds), the newly-provisioned EC2 instance should be running with passed status checks

    ![aws_capistrano7](https://cloud.githubusercontent.com/assets/761959/13194971/6a74b324-d7df-11e5-9f92-557a7df19b1b.png)

- Right-click on your instance, and select **Connect** for instructions on how to connect to your EC2 instance

    ![aws_capistrano8](https://cloud.githubusercontent.com/assets/761959/13194985/f29e8d38-d7df-11e5-9d31-51c3c73dfaf1.png)

- Back in local Terminal, change the permissions on your SSH private key file `sudo chmod 400 ~/.ssh/md_merchant.pem` (requires local machine password). This is a security constraint required for AWS remote login
- Login to your EC2 instance `ssh -i ~/.ssh/md_merchant.pem ec2-user@54.169.49.229` (NOTE: your actual IP address will be different - refer to the address shown in your AWS **Connect** dialog pop-up). You should see the following lines in Terminal:

        The authenticity of host '54.169.49.229 (54.169.49.229)' can't be established.
        RSA key fingerprint is 1a:92:7f:4d:10:bf:6a:43:d6:b1:cf:15:cd:1b:75:56.
        Are you sure you want to continue connecting (yes/no)? yes
        Warning: Permanently added '54.169.49.229' (RSA) to the list of known hosts.
        
               __|  __|_  )
               _|  (     /   Amazon Linux AMI
              ___|\___|___|
        
        https://aws.amazon.com/amazon-linux-ami/2015.09-release-notes/
        [ec2-user@ip-172-30-0-91 ~]$ 

- You are now logged in to your EC2 instance. If you enter `pwd` you should see 

        [ec2-user@ip-172-30-0-91 ~]$ pwd
        /home/ec2-user

---