# Introduction

Here lie my notes on using and setting up Arch Linux.

**Table of Contents**

- [Terminology](#terminology)
- [Initial Setup](#initial-setup)
- [Extra Packages](#extra-packages)
- [AUR Packages](#aur-packages)
- [Uninstall Packages](#uninstall-packages)
- [Misc](#misc)

## Terminology

- [Display manager](https://wiki.archlinux.org/index.php/display_manager) - the login manager that a user is greeted with after the boot process

## Initial Setup

Official setup guide https://wiki.archlinux.org/index.php/Installation_guide

Lots of help from [this Lifehacker article](https://lifehacker.com/5680453/build-a-killer-customized-arch-linux-installation-and-learn-all-about-linux-in-the-process). However, this is also loosely based on [this cheatsheet](https://u.cubeupload.com/On0hJE.jpg). 

Edit: Other renditions of Arch Linux setup http://ticki.github.io/blog/setting-up-archlinux-on-a-lenovo-yoga/

Boot from live USB or CD/DVD, then the following command line commands

```shell
# Check internet
ping archlinux.org

# Ensure time
timedatectl set-ntp true

# Partitioning hard drive using fdisk or cfdisk
# Here we're using Masterboot Record (MBR)
# Arch Linux: https://wiki.archlinux.org/index.php/Partitioning
# On using fdisk: https://www.howtogeek.com/106873/how-to-use-fdisk-to-manage-partitions-on-linux/
# Swap space recommendations: https://www.cyberciti.biz/tips/linux-swap-space.html
fdisk -l /dev/sda # List out partitions
fdisk /dev/sda # Replace if appropriate
# Delete all partitions, if you want to start off new
# Change boot table type to DOS, not GPT for this setup
# Make two partitions
# +256M = 256 MB
# +5G = 5 GB
# t (Change partition type)
#    Linux swap (4GB) # Change according to your RAM setup
#    Linux (The Rest)
# Make the Linux partition bootable, there should be a letter to turn that on while in fdisk 

# Format partitions to ext4
mkfs.ext4 /dev/sda1
mkfs.ext4 /dev/sda2

# Check correct formatting
lsblk -f

# Turn on swap file
# More: https://wiki.archlinux.org/index.php/Swap
mkswap /dev/sda2
swapon /dev/sda2
swapon --show # Check swap configuration correct
cat /etc/fstab # See addition of partition to file system as swap

# Install base packages
# Creates home,bin,boot,dev,etc,lib,lib64,...
pacstrap /mnt base base-devel

# Generate fstab
genfstab -U /mnt >> /mnt/etc/fstab

# Change root into new system
arch-chroot /mnt

# Time zone setting
ln -sf /usr/share/zoneinfo/America/Los_Angeles /etc/localtime

# Local setting
# ...Edit the /etc/locale-gen and uncomment en_US.UTF-8 UTF-8
locale-gen

# Edit /etc/locale.conf with
LANG=en_US.UTF-8

# Edit package manager settings
# Uncomment [multilib] if using 64-bit
nano /etc/pacman.conf

# Download changes
pacman -Sy
pacman -S vim # Install for easier editing instead of using nano

# Make passwords
passwd # Password for root
useradd -m -G wheel johnjoe
passwd johnjoe

# Edit sudoers file
# Uncomment the line with %wheel ALL=(ALL) All
visudo

# Install GRUB bootloader
# Target flag is optional, usually.
pacman -S grub-bios
grub-install --target=i386-pc --recheck /dev/sda
pacman -S os-prober # If dual booting
grub-mkconfig -o /boot/grub/grub.cfg

# Exit and reboot to Arch finally!
exit
umount /mnt
reboot

# When in Arch, you'll want to setup sound
sudo pacman -S alsa-utils
alsamixer

# Install Xorg
sudo pacman -S xorg-server xorg-xinit xterm

# Install desktop environment and display manager
sudo pacman -S xfce3 xfce4-goodies # For example
sudo pacman -S lightdm-gtk-greeter
systemctl enable lightdm.service # Enable LightDM display manager

# Install AUR package manager e.g. pacaur
mkdir aur # Create directory for AUR packages temporarily
cd aur
git clone https://aur.archlinux.org/cower.git
cd cower
makepkg -si
git clone https://aur.archlinux.org/

# If issues occur...
# Source: https://bbs.archlinux.org/viewtopic.php?pid=1493572#p1493572
curl -L -O https://aur.archlinux.org/packages/co/cower/cower.tar.gz
tar -zxvf cower.tar.gz 
cd cower
makepkg -s --skippgpcheck
sudo pacman -U cower-*.pkg.tar.xz 
```

## Extra Packages

```shell
# Needed for some development packages in R
sudo pacman -S gcc-fortran
AUR Packages
# Needed for SSH key generation
sudo pacman -S openssh

# Office tools
sudo pacman -S libreoffice-fresh

# PDF viewer and annotator
sudo pacman -S okular

# Blue-light filter
# Geolocation: http://www.geonames.org/
sudo pacman -S redshift

# LaTeX
# source: https://techknight.eu/2015/09/30/setup-latex-environment-linux-manjaro-pacman/
sudo pacman -S texlive-most

# udiskie for automounter for removeable media
sudo pacman -S udisks2
sudo pacman -S udiskie
```

## AUR Packages

```shell
# Zotero reference manager
pacaur -S zotero
```

## Uninstall Packages

```shell
sudo pacman -Rns package-name
```

## Misc

```
# Remove unused packages (orphans)
# https://wiki.archlinux.org/index.php/Pacman/Tips_and_tricks#Removing_unused_packages_.28orphans.29
pacman -Rns $(pacman -Qtdq)
```