1. Install postmarketOS on your device, this gives you a rootfs or `/` partition and a boot or `/boot` partition. we are going to use the boot partition for our kernel later. We will call this directory `$alarm` from now on.
1. ssh onto your device and become root.

        $ ssh user@172.16.42.1
        $ sudo su
        # alarm="/path/to/arch/install"
1. Install the required paackges for pacman: 

        # apk add pacman pacman-makepkg arch-install-scripts dirmngr
1. get the pacman.conf file

        # wget "https://github.com/AriaMoradi/pmOS_to_ArchLinuxARM/raw/main/pacman.conf.aarch64"
        # mv pacman.conf.aarch64 /etc/pacman.conf
1. Choose a partition for bootstraping the Arch Linux rootfs partition. We will refer to `$alarm` for the partition. You can also use a directory as as your root partition, if so create a mount point for it: `sudo chown root:root $alarm && sudo mount --bind $alarm $alarm`
1. Initialize pacman and it's keyrings 

        # pacman -Sy
        $ pacman-key --init
        # pacman-key -r 77193F152BDBE6A6 && sudo pacman-key --lsign-key 77193F152BDBE6A6 # trust archlinuxarm signing keys
        # pacman-key -r 29DF2D441A1BEDD7 && sudo pacman-key --lsign-key 29DF2D441A1BEDD7 # trust Danct12 signing keys
        # pacman -S archlinuxarm-keyring danctnix-keyring # this will give erros but it's fine!
        # pacman-key --populate archlinuxarm
        # pacman-key --populate danctnix

1. bootstrap your Arch Linux install and chroot into it

        # pacstrap -M $alarm base sudo networkmanager danctnix-usb-tethering openssh nano
1. finish your arch install configuration according to https://wiki.archlinux.org/title/Installation_guide#Configure_the_system

        # cp /etc/pacman.conf $alarm/etc
        # arch-chroot $alarm

    1. Take care of Timezone

            # ln -sf /usr/share/zoneinfo/Region/City /etc/localtime
            # hwclock --systohc
    1. Take care of Localization

            # nano /etc/locale.gen
            # locale-gen
            # nano /etc/locale.conf
    1. Take care of Network configuration

            # nano /etc/hostname
            # nano /etc/hosts
            # systemctl enable usb-tethering.service
            # systemctl enable sshd
    1. Take care of root password

            # passwd

    1. (Optional) add a user and configure sudo: https://wiki.archlinux.org/title/users_and_groups

1. umount the partition and wait for sync if necessary 

        $ umount $alarm
1. Copy contents of `$alarm` over contents of rootfs partition of a sdcard or flash it into your phone. (I haven't figured out a reliable way to do this, do your own research and give back!)
1. Profit 