1. Install postmarketOS on your device, this gives you a rootfs or `/` partition and a boot or `/boot` partition. we are going to use the boot partition for our kernel later.
1. ssh onto your device.
1. Install the required paackges for pacman: 

        $ sudo apk add pacman pacman-makepkg arch-install-scripts dirmngr
1. get the pacman.conf file

        $ wget "https://github.com/AriaMoradi/pmOS_to_ArchLinuxARM/raw/main/pacman.conf.aarch64"
        $ sudo chown root:root pacman.conf.aarch64
        $ sudo mv pacman.conf.aarch64 /etc/pacman.conf
1. Choose a partition for bootstraping the Arch Linux rootfs partition. We will refer to `$alarm` for the partition. You can also use a directory as as your root partition, if so create a mount point for it: `sudo chown root:root $alarm && sudo mount --bind $alarm $alarm`
1. Initialize pacman and it's keyrings 

        $ sudo pacman -Sy
        $ sudo pacman-key -r 77193F152BDBE6A6 && sudo pacman-key --lsign-key 77193F152BDBE6A6 # trust archlinuxarm signing keys
        $ sudo pacman-key -r 29DF2D441A1BEDD7 && sudo pacman-key --lsign-key 29DF2D441A1BEDD7 # trust Danct12's key signing keys
        $ sudo pacman -S archlinuxarm-keyring danctnix-keyring # this will fail but it's fine
        $ sudo pacman-key --populate danctnix
1. bootstrap your Arch Linux install and chroot into it

        $ pacstrap $alarm sudo networkmanager danctnix-usb-tethering openssh
        $ chroot $alarm
1. finish your arch install configuration following all the steps from https://wiki.archlinux.org/title/Installation_guide#Time_zone until the `Boot loader` section. 