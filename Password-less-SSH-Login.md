Frequently accessing servers and typing in passwords all the time will be a
hassle. Enter `ssh-keygen` and friends.

## Commands

```
ssh-keygen              # Generate SSH key
ssh-copy-id user@host   # Match SSH key on remote server
ssh user@host           # Check if things worked
```

## Example

```
not-marco@rinzwind-desktop:~$ ssh-keygen
Generating public/private rsa key pair.
Enter file in which to save the key (/home/not-marco/.ssh/id_rsa):
Created directory '/home/not-marco/.ssh'.
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /home/not-marco/.ssh/id_rsa.
Your public key has been saved in /home/not-marco/.ssh/id_rsa.pub.
The key fingerprint is:
b1:25:04:21:1a:38:73:38:3c:e9:e4:5b:81:e9:ac:0f not-marco@rinzwind-desktop
The key's randomart image is:
+--[ RSA 2048]----+
|.o= . oo.        |
|*B.+ . .         |
|*=o .   o .      |
| = .     =       |
|. o     S        |
|E.               |
| o               |
|  .              |
|                 |
+-----------------+
not-marco@rinzwind-desktop:~$ ssh-copy-id not-marco@127.0.0.1
not-marco@127.0.0.1's password:
Now try logging into the machine, with "ssh 'not-marco@127.0.0.1'", and check in:

  ~/.ssh/authorized_keys

to make sure we haven't added extra keys that you weren't expecting.
```

## Nickname for server

Create file `~/.ssh/config` with something similar.

```
Host turk
  User root
  HostName ec2-67-202-21-122.compute-1.amazonaws.com
```

so then to SSH into this server, you'll only need to do the following

```
ssh turk
```

## Sources

- [How can I set up password-less SSH login?](http://askubuntu.com/a/46935)
- [SSH login without password](https://linuxconfig.org/passwordless-ssh)
- [GitHub Help on SSH Keys](https://help.github.com/articles/connecting-to-github-with-ssh/)
- [Creating remote serve nicknames](https://www.saltycrane.com/blog/2008/11/creating-remote-server-nicknames-sshconfig/)