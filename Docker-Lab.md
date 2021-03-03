# Ubuntu VM Setup
First and foremost, always attach the VM to the LAN. After adding records to the DNS, I was tasked with creating an admin user of my own. adduser is the necessary command, and you'll need to sudo unless you are root. You can then add a user to the admin group by typing usermod -aG adm username. Adm is the name of the admin group, differing from the CentOS group of wheel. Like usual, you can disable SSH root access by editing the config file. **If you still have a problem becoming root user via as your user, visudo as root and under # user privilege specification, type username ALL=(ALL) ALL and save. This manually forces your user to have sudo powers.**
![](https://i.imgur.com/V22xcO0.png)

# Docker-Compose
This term is bar none the most used term when it came to this lab. The most important parts are all about using compose with a yml to create the ability for the site to register as a WordPress site and holds the data for it, while docker-compose up runs the damn thing. From there it was just navigating to the site and building a humble webpage without an ounce of html code. Thank god.

# MANDATORY REFLECTIVE PORTION
This lab was easy thanks to all of the detailed guides, all of which are on Docker's website. I honestly couldn't explain them any better then the devs themselves. Definitely use PuTTY over Powershell for SSH, it was all smooth sailing.