© 2025 Abdoallah Sharaf

We will perform much of our analyses on SequAna_Students's
computational server that is creatively named 'SequAna_Students'.


To connect to SequAna_Students we will use ssh.

[What is ssh?](https://www.one.com/en/hosting/what-is-ssh?gclid=Cj0KCQiA1ZGcBhCoARIsAGQ0kkrTFwKizUcQFfXtTDS4WRrrzbZaVqN39hW5ROgMA8ilhZUerT15aWAaAnqlEALw_wcB)

To connect using ssh, we will use ssh-keys.

What are [ssh-keys](https://jumpcloud.com/blog/what-are-ssh-keys)?

> **Exercise:** Generate a pair of ssh-keys. Send the public key to Abdo for installation on the server. N.B. if working on Windows, try to use the Open SSH Client on the command line with the command: `ssh-keygen`. For both Windows and mac, the key should be saved to the default location which should be a hidden folder called `.ssh` inside your user's base directory.

<details>
<summary>Hint</summary>

```
ssh-copy-id bio16840@134.34.119.87
```
</details>

> **Exercise:** ssh into the SequAna_Students server once Abdo has installed your SSH keys. Ask Abdo for SequAna's IP. (optional) [set up](https://linuxize.com/post/using-the-ssh-config-file/) a 'config' file in '.ssh' so that you don't have to enter your IP and username every time you want to 
- I create an account for the course "bio16840" that we we all going to share, with different access keys off course. You can access the server using:

````bash
ssh bio16840@134.34.119.87
````


## Getting files in and out of the server

There will be many occasions where you want to either load files onto the server or take files off of their server.

We will cover that now.

The most common way to do this is using [scp](https://linuxize.com/post/how-to-use-scp-command-to-securely-transfer-files/) (secure copy).

````bash
scp [file] bio16840@134.34.119.87:
scp bio16840@134.34.119.87:[file] ./
````


