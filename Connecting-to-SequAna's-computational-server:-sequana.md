We will perform much of our analyses on SequAna's
computational server that is creatively named 'sequana'.


To connect to sequana we will use ssh.

[What is ssh?](https://www.one.com/en/hosting/what-is-ssh?gclid=Cj0KCQiA1ZGcBhCoARIsAGQ0kkrTFwKizUcQFfXtTDS4WRrrzbZaVqN39hW5ROgMA8ilhZUerT15aWAaAnqlEALw_wcB)

To connect using ssh, we will use ssh-keys.

What are ssh-keys?(https://jumpcloud.com/blog/what-are-ssh-keys)

> **Exercise:** Generate a pair of ssh-keys. Send the public key to Ben for installation on the server along with your username. N.B. if working on Windows, try to use the Open SSH Client on the command line with the command: `ssh-keygen`. For both Windows and mac, the key should be saved to the default location which should be a hidden folder called `.ssh` inside your user's base directory.

> **Exercise:** ssh into the SequAna server once Ben has installed your SSH keys. Ask Abdo for SequAna's IP. (optional) [set up](https://linuxize.com/post/using-the-ssh-config-file/) a 'config' file in '.ssh' so that you don't have to enter your IP and username every time you want to 

````bash
ssh [sequana]
````
> **Exercise:** Based on your CL training, create a directory with your name on the sequana (VTK23) home directory.



## Getting files in and out of the server
Obviously, there will be many occasions where you want to either load files onto the server or take files off of their server.

We will cover that now.

The most common way to do this is using [scp](https://linuxize.com/post/how-to-use-scp-command-to-securely-transfer-files/) (secure copy).

````bash
scp [file] sequana:
scp sequana:[file] ./
````

> **Exercise**: Try to upload [this](https://github.com/SequAna-Ukon/VTK2023/blob/main/CL_VTK_data/1kP_Sample_List.csv) file to your directory on sequana and pull it down.

