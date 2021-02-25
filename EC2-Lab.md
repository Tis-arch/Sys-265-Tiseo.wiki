# Setting Up Instances
With access to AWS, we can grab a number of images to use at practically any time. Unless you wanna pay, however, when creating instances, always use free eligible instances. For this lab specifically, I had to use a Red Hat instance. Pick the Micro instance for the free experience.
In instance details, keep everything default, so we don't burn any credit. Our storage should be 10 gig. From there, we can just review and launch.
Title the key whatever you want, but save that shit, possibly multiple times if you're using this in the long term because you are not downloading that private key again.
Despite having PuTTY, I used the google secure shell, which you can nab off of the web store for free. When using it, the host name is just the public IPv4, which you can find right in the instance description. Our user is named EC2-User by default. On the SSH extension for google, you can directly browse for the file and link it to the service to directly log in. You cannot access root as far as I know, so keep your sudo handy for the following steps.
That key lets the Amazon servers know "Hey, that's our guy." It's a sort of guest list that's only available to you unless you spread your key.

# Installing Python
If you know how to install Python on Red Hat, you know how to install it on here, since it's literally just that. Type in:
yum -y install @development
yum -y install python36
The first installs some compiling tools that is necessary for Python. The second is Python itself.

#HTTP
We can create a web page rather easily. Make and switch to a directory: test-firewall. For our page we need an index.html, so echo any message you like to that file.
To listen in on the page, we need to execute python -m http.server 9000 (9k being the port.) To get there, we need to use the DNS link we can find in the instance information, and add the port. You'll get a timeout. What's wrong? Well we need to create a rule for the port. In AWS, go to security, into our security group, and add an inbound rule for that port using TCP. Make the source whatever allows you to navigate to it. 0.0.0.0 always works but is less secure. 

#RDP Into Windows Host
Set up a Windows host with generally the same settings we used for Red Hat; except you'll wanna add some rules from the get-go near the end of the setup. Add port 3389 to your group for RDP traffic which will allow you to enter remotely. When you got the instance running, right click on the instance to open an action menu, and retrieve the admin password. It's long, so save it in a text file. Your username to RDP into is just "Administrator." Happy hunting.

# MANDATORY REFLECTIVE COMPONENT
I've not done much with Red Hat before but I am glad there are easy to access guides for installing and troubleshooting, despite not needing to troubleshoot this lab. AWS is relatively straightforward when using EC2 and I can honestly see it being a real good experimentation tool with easy to access configurations.