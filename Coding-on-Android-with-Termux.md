## General resources

- Get started with Termux http://www.makeuseof.com/tag/use-linux-command-line-android-termux/
- SSH with Termux https://termux.com/ssh.html
- Installing rclone on Termux https://github.com/ncw/rclone/wiki/rclone-on-Android-with-Termux

## Errors were encountered while processing...

If you run into a similar error, just remove the offending package and the install it back.

Say, you saw this

```
Errors were encountered while processing:
/data/data/com.termux/files/usr/var/cache/apt/archives/openssl_1.1.1b-1_aarch64.deb
```

Then you would run the following

```
pkg uninstall openssl-tool
pkg upgrade
pkg install openssl-tool