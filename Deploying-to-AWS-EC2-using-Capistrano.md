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

### 2. Setup EC2 instance with Ruby and RVM

Step by step instructions to setup your EC2 server for deploying a Rails application. Reference [here](http://www.sitepoint.com/deploy-your-rails-app-to-aws/)

- Switch to root user

        ubuntu@ip-172-30-0-100:~$ sudo -s
        sudo: unable to resolve host ip-172-30-0-100
        
- Update system and install Ubuntu packages

        # from root@ip-172-30-0-100:~# 
        apt-get update
        apt-get -y upgrade
        apt-get -y install build-essential libmagickcore-dev imagemagick libmagickwand-dev libxml2-dev libxslt1-dev git-core nginx redis-server curl nodejs htop
        
- Create a new user **deploy** and assign admin permissions

        # from root@ip-172-30-0-100:~# 
        useradd -m -g staff -s /bin/bash deploy
        chmod +w /etc/sudoers
        echo "deploy ALL=(ALL:ALL) ALL" >> /etc/sudoers
        chmod -w /etc/sudoers

        # set password for user 'deploy'
        passwd deploy
        
- Install RVM

        # from root@ip-172-30-0-100:~# 
        curl -L https://get.rvm.io | bash -s
        echo "source /etc/profile.d/rvm.sh" >> /etc/bash.bashrc
        . /etc/profile.d/rvm.sh &> /dev/null
        
        # Set Rails environment
        echo "RAILS_ENV=production" >> /etc/environment
        
        # Adding a gemrc file to deploy user
        echo -e "verbose: true\nbulk_threshold: 1000\ninstall: --no-ri --no-rdoc --env-shebang\nupdate: --no-ri --no-rdoc --env-shebang" > /home/deploy/.gemrc
        chmod 644 /home/deploy/.gemrc
        chown deploy:staff /home/deploy/.gemrc
        
- Set up SSH access for code deployment

        # from root@ip-172-30-0-100:~# 
        mkdir /home/deploy/.ssh
        chmod 700 /home/deploy/.ssh
        chown deploy:staff /home/deploy/.ssh

- Grant 'deploy' user access to GitHub repository for deployment. Generate a key pair for 'deploy' user:

        su - deploy
        deploy@ip-172-30-0-100:~$ ssh-keygen
        
        Generating public/private rsa key pair.
        Enter file in which to save the key (/home/deploy/.ssh/id_rsa): 
        Enter passphrase (empty for no passphrase): 
        Enter same passphrase again: 
        Your identification has been saved in /home/deploy/.ssh/id_rsa.
        Your public key has been saved in /home/deploy/.ssh/id_rsa.pub.
        The key fingerprint is:
        66:e2:7d:9f:dd:5e:df:dc:17:6b:6d:98:31:ea:df:db deploy@ip-172-30-0-100
        The key's randomart image is:
        +--[ RSA 2048]----+
        |                 |
        |                 |
        |                 |
        |                 |
        |      . S        |
        |     . =      o. |
        |      . . .  . ==|
        |         . ..oo*X|
        |           .+.++E|
        +-----------------+

        deploy@ip-172-30-0-100:~$ cat .ssh/id_rsa.pub
        deploy@ip-172-30-0-100:~$ exit

- Copy the output and [set as your deploy key on GitHub](https://help.github.com/articles/generating-an-ssh-key/)

- When Capistrano is run on the local machine, it will connect to the EC2 server via SSH to remotely pull down the latest code from GitHub and deploy it into production, using the above key `id_rsa.pub` as a GitHub deploy key.

- For local machine to remotely control the EC2 instance, it requires AWS authentication. To do this, you need to copy your local machine's public key into `authorized_keys` for the EC2 instance.

- Generate a new SSH public key **on local machine**, reference [here](https://help.github.com/articles/generating-a-new-ssh-key/)

        mhan@Mingdings-MacBook-Air:~$ ssh-keygen -t rsa -b 4096 -C "hanmd82@gmail.com"
        
        Generating public/private rsa key pair.
        Enter file in which to save the key (/Users/mhan/.ssh/id_rsa): md_merchant
        Enter passphrase (empty for no passphrase): 
        Enter same passphrase again: 
        Your identification has been saved in md_merchant.
        Your public key has been saved in md_merchant.pub.
        The key fingerprint is:
        45:4d:2f:76:be:c4:94:2f:e9:48:50:05:c7:0b:a2:42 hanmd82@gmail.com
        The key's randomart image is:
        +--[ RSA 4096]----+
        |          .o++o  |
        |      E  ...oo.. |
        |     .   .o.o.=. |
        |      . .. o *.o |
        |       .S   . * .|
        |           . + o |
        |            . o  |
        |                 |
        |                 |
        +-----------------+
        
- Add new SSH key to the `ssh-agent` - reference [here](https://help.github.com/articles/adding-a-new-ssh-key-to-the-ssh-agent/)

        mhan@Mingdings-MacBook-Air:~$ eval "$(ssh-agent -s)"
        Agent pid 29576

        mhan@Mingdings-MacBook-Air:~$ ssh-add ~/.ssh/md_merchant
        Identity added: /Users/mhan/.ssh/md_merchant (/Users/mhan/.ssh/md_merchant)
        
        mhan@Mingdings-MacBook-Air:~$ cat ~/.ssh/md_merchant.pub
        
- Copy the output and paste into `authorized_keys` file on your EC2 instance

        # from root@ip-172-30-0-100:~# 
        root@ip-172-30-0-100:~# vi /home/deploy/.ssh/authorized_keys
        # paste and save with Vim

        chmod 600 /home/deploy/.ssh/authorized_keys
        chown deploy:staff /home/deploy/.ssh/authorized_keys
        
- Install Ruby 2.2.2

        # from root@ip-172-30-0-100:~# 
        rvm install 2.2.2
        
        # Add user deploy to rvm group
        usermod -a -G rvm deploy
        
        rvm use 2.2.2 --default
        # should see Using /home/ubuntu/.rvm/gems/ruby-2.2.2

        ruby -v
        # should see ruby 2.2.2p95 (2015-04-13 revision 50295) [x86_64-linux]
        
        # Reboot system
        reboot

        Broadcast message from ubuntu@ip-172-30-0-100
          (/dev/pts/0) at 7:56 ...
        
        The system is going down for reboot NOW!
        Connection to 54.169.75.178 closed by remote host.
        Connection to 54.169.75.178 closed.
        
- After a short pause, SSH into EC2 instance again (`ssh -i ~/.ssh/md_merchant.pem ubuntu@54.169.75.178`) and check installation

        ubuntu@ip-172-30-0-100:~$ rvm list
        
        rvm rubies
        
        =* ruby-2.2.2 [ x86_64 ]
        
        # => - current
        # =* - current && default
        #  * - default
        
        ubuntu@ip-172-30-0-100:~$ ruby -v
        ruby 2.2.2p95 (2015-04-13 revision 50295) [x86_64-linux]

---