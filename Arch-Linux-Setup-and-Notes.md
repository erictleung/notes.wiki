# Initial Setup

Official setup guide https://wiki.archlinux.org/index.php/Installation_guide

Boot from live USB or CD/DVD, then the following command line commands

```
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
fdisk /dev/sda
# +256M = 256 MB
# +5G = 5 GB
# t (Change partition type)
#    BIOS boot (512MB)
#    Linux swap (4GB)
#    Linux filesystem (The Rest)

# Format partitions to ext4
mkfs.ext4 /dev/sda1
mkfs.ext4 /dev/sda2

# Check correct formatting
lsblk -f

# Turn on swap file
mkswap /dev/sda2
swapon /dev/sda2

# Install base packages
# Creates home,bin,boot,dev,etc,lib,lib64,...
pacstrap /mnt base base-devel

# Generate fstab
genfstab -U /mnt > /mnt/etc/fstab

# Change root into new system
arch-chroot /mnt

# Time zone setting
ln -sf /usr/share/zoneinfo/America/Los_Angeles /etc/localtime

# Local setting
# ...Edit the /etc/locale-gen and uncomment en_US.UTF-8 UTF-8
locale-gen

# Edit /etc/locale.conf with
LANG=en_US.UTF-8
```