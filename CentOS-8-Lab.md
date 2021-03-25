# SSH Root Login Disabling
Same as normal, just go into the sshd_config file and change yes to no, and restart the sshd service.

# nmcli
In this lab, I changed my IP with nmcli instead of nmtui. nmtui requires less memorization, but cli is gui-less. To change the ip, I used nmcli con mod ens192 ipv4.addresses 10.0.5.234/24. ens192 is my connection name, so that changes depending on what yours is named, and REMEMBER TO ADD THAT NOTATION AT THE END. ipv4.addresses can also be switched with .gateway or .dns to configure the connection for those. 


# Cockpit
Getting cockpit is easy, just yum install cockpit.socket. Once you do, systemctl start cockpit.socket, and check status just to make sure it's active and listening. To get that web terminal working, we need to open port 9090, using the --add-port part of the firewalld

# Windows Domain Admins to Sudoers
When you've joined the domain, adding the group is decently easy. In visudo, check for the line where %wheel is given access to all commands. Under that, add %JOHN\\Domain\ Admins      ALL=(ALL) ALL. John is my NETBIOS name, so when my domain is named john.local, it's just JOHN to address it. Note that any spaces in the name of the group are inserted after a \.

# Adding more machines
You're gonna need to install cockpit on every machine you wanna add, as well as add it to the domain. On your primary machine you wish to power on to control them all, download cockpit-dashboard with yum install cockpit-dashboard. The dashboard is not installed with the default installation.
