## Prerequisites

- pem file for the server

## Generate SSH Keys on Client

1. Open a terminal on your client.
2. Generate an ssh key `ssh-keygen -t rsa -b 2048 -C "<username>@<server>" -f ~/.ssh/<filename>`. The -C option is a comment to accompany the key and the -f option is where the keyfile is saved. For the filename, do not add an extension. For example, call it id_carbonfootprint.
3. Edit your ssh config file so the new key is automatically used when logging in to the server. In your user directory, open .ssh/config (or create it if it doesn't exist).

```
    Host ec2-18-216-229-179.us-east-2.compute.amazonaws.com
       IdentityFile ~/.ssh/id_carbonfootprintapp
```

## Create User

1. Login to the server. On linux, use the command `ssh -i <filename>.pem <username>@<server>` where the username is the one that is paired to the pem file.
2. Create a new user with the command `adduser <name>` and answer the prompts.
3. Give the new user sudo permissions with `sudo usermod -aG sudo <name>`.
4. Navigate to the home directory of the new user `cd /home/<user>`.
5. Make a .ssh directory `mkdir .ssh`.
6. In your favorite available text editor, create and open an authorized_keys file `vim .ssh/authorized_keys`.
7. Copy the newly generated public key from the client `cat ~/.ssh/<filename>.pub` and paste it into the authorized keys file on the remote server.