# VM Setup
For this lab specifically I had a controller on Ubuntu and two CentOS VMs for running ansible. Aside from adding records to the DNS, add a named user and deployer account (with sudo powers) on controller and add a sudo power deployer on both ansibles.

#Installing Ansible
On your controller, use sudo apt install ansible sshpass python3-paramiko, or just ansible if you wanna install more stuff later. 

# Speeding Things Up with Passwordless Entry
On each linux system, I recommend you make a file under /etc/sudoers.d. Name it whatever you want, but put the following:
deployer(tab)ALL=(ALL)(tab)NOPASSWD: ALL (any (tab) is just a tab input, since I can't manually on this wiki.
Do this in the same directory on each system. After that, go through the ssh-key creation process and ssh-copy-id to the other machines. Evaluate your agent and add a sort of "lease time" with ssh-add -t (time in seconds). 

# Preparing Hosts
For linux, you'll be needing to do some prep in the form of making a file directory. An ansible directory under your deployer directory. Add a roles directory under that, to store role YAML files. Pinging them will work easily, unlike the ssh you'll have to do into any Windows hosts before it wants to work. You'll also have to install an OpenSSH server on your windows server if you wish to use controller to ssh into it. Exact powershell commands are in the code page.

# What code page?
[This code page.](https://github.com/Tis-arch/Sys-265-Tiseo/blob/main/Ansible%20Lab%20Code%20Page)