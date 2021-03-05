# Installing Vault
Have Docker and default-jfe.
[Files to change. Copy-Paste these to not have an aneurysm.](https://github.com/Tis-arch/Sys-265-Tiseo/blob/main/Vault%20Build%20Document)
![Navigate to hostname:8200, and the process begins.](https://i.imgur.com/P2IXJEf.png)
Go through this and get yourself a root token and keys from the GUI setup.
Now there is GUI stuff, but let's make a secret in...

# COMMAND LINE BABYYYYY
**This will not affect the container version that we've launched. This is its own thing. If you just want to make a Vault with Docker, you're basically done.** First and foremost you will need to use a different terminal instance. I used my management server to run the server itself via ssh and did some actual extra stuff on my docker server. Installing vault without a GUI to work with is weird, but possible. You'll first need to acquire the HashiCorp GPG key. Use curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo apt-key add -. Next we need the HashiCorp Linux repository with (sudo) apt-add-repository "deb [arch=amd64] https://apt.releases.hashicorp.com$(lsb_release -cs) main". After that, it's simply installing vault. If you have the server running right now, shut it down real quick and make sure to have your terminals ready.

On your server running terminal, launch the dev server by typing vault server -dev. On your other terminal, run export VAULT_ADDR='http://127.0.0.1:8200'. This will enable you to communicate with the dev server. Save the unseal key you get somewhere nice and tidy for later. Set your VAULT_TOKEN variable to your generated root token from the website. Like GUI vault, you need a token to interact with your vault. Your server should be up now, so check with vault status.
![Here's what you should have if you did this all right.](https://i.imgur.com/8HfiCfS.png)

# Secret Creation
Now let's make ourselves a secret, real quick. Use vault kv put (path of choice) (key)=(value). ![Here's a sample.](https://i.imgur.com/6BnCVr2.png)
