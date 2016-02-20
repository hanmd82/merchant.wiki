## Summary
This guide walks through the process of creating a cloud server using Amazon Web Services free-tier, configuring it to run as a deployment server (instead of Heroku) and setting up a deployment workflow using [Capistrano](http://capistranorb.com/#)

### 1. Create and login to a new EC2 instance

- Create an AWS account (you will be eligible for one year free-tier). Navigate to the EC2 Dashboard in Singapore region

    ![aws_capistrano1](https://cloud.githubusercontent.com/assets/761959/13194873/47b7c62c-d7db-11e5-82a7-62c2f49d163e.png)

- Click on 'Launch Instance' and select **Ubuntu Server 14.04 LTS (HVM), SSD Volume Type - ami-25c00c46**

    ![aws_capistrano2](https://cloud.githubusercontent.com/assets/761959/13194889/adacb690-d7db-11e5-887f-2891ceaf0359.png)

- Select **General purpose: t2.micro** and click 'Review and Launch'

    ![aws_capistrano3](https://cloud.githubusercontent.com/assets/761959/13194895/e9ec1ad8-d7db-11e5-860a-9e700c418bf9.png)

- At the review page, click 'Launch'

    ![aws_capistrano4](https://cloud.githubusercontent.com/assets/761959/13195107/254c80ce-d7e4-11e5-8a62-19e946aaa06b.png)

- Associate a key pair to this EC2 instance to enable secure remote login:

    ![aws_capistrano5](https://cloud.githubusercontent.com/assets/761959/13195125/ae63f1ee-d7e4-11e5-9e86-cb73957ae39d.png)

    - Select **Create a new key pair**, enter a name for the key pair and click 'Download key pair'
    - A file (e.g. **md_merchant.pem**) will be downloaded into your Downloads directory. This is an SSH private key that ensures that only this machine can remote login to this EC2 instance via SSH
    - Store this file securely - it can only be downloaded once for this EC2 instance, and cannot be retrieved from AWS if lost. You can move the file to your local machine's SSH directory via the Terminal command `mv ~/Downloads/md_merchant.pem ~/.ssh/`

- In the AWS page, click 'Launch Instances'. You will be brought to the post-launch page

    ![aws_capistrano6](https://cloud.githubusercontent.com/assets/761959/13195130/d0998d1e-d7e4-11e5-8457-28f660e6686d.png)

- Click on **View Instances** to be taken back to the AWS EC2 console to view your new instance. After a short initialization time (about 30 seconds), the instance should have passed status checks

    ![aws_capistrano7](https://cloud.githubusercontent.com/assets/761959/13195157/8e915e78-d7e5-11e5-974b-f533f44c462a.png)

- Right-click on your instance, and select **Connect** for instructions on how to connect to your EC2 instance

    ![aws_capistrano8](https://cloud.githubusercontent.com/assets/761959/13195196/dc0b66b6-d7e6-11e5-8a46-ccdeffae5a1f.png)

- Back in local Terminal, change the permissions on your SSH private key file `sudo chmod 400 ~/.ssh/md_merchant.pem` (requires local machine password). This is a security constraint required for AWS remote login
- In local Terminal, login to your EC2 instance `ssh -i ~/.ssh/md_merchant.pem ubuntu@54.169.75.178` (NOTE: your actual IP address will be different). You should see the following:

        The authenticity of host '54.169.75.178 (54.169.75.178)' can't be established.
        RSA key fingerprint is b5:f4:d4:ff:dd:3c:03:37:6d:53:aa:34:f6:a9:36:6b.
        Are you sure you want to continue connecting (yes/no)? yes
        Warning: Permanently added '54.169.75.178' (RSA) to the list of known hosts.
        Welcome to Ubuntu 14.04.3 LTS (GNU/Linux 3.13.0-74-generic x86_64)
        
         * Documentation:  https://help.ubuntu.com/
        
          System information as of Sat Feb 20 07:14:58 UTC 2016
        
          System load: 0.16             Memory usage: 5%   Processes:       81
          Usage of /:  9.9% of 7.74GB   Swap usage:   0%   Users logged in: 0
        
          Graph this data and manage this system at:
            https://landscape.canonical.com/
        
          Get cloud support with Ubuntu Advantage Cloud Guest:
            http://www.ubuntu.com/business/services/cloud
        
        0 packages can be updated.
        0 updates are security updates.
        
        
        
        The programs included with the Ubuntu system are free software;
        the exact distribution terms for each program are described in the
        individual files in /usr/share/doc/*/copyright.
        
        Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
        applicable law.
        
        ubuntu@ip-172-30-0-100:~$ 

- You are now logged in to your EC2 instance. If you enter `pwd` you should see 

        ubuntu@ip-172-30-0-100:~$ pwd
        /home/ubuntu

---