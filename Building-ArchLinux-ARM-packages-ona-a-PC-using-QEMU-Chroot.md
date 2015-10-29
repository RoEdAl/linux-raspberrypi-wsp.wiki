On a PC witch **ArchLinux** or **Manjaro** installed:

1. Build and install `binfmt-support` package.
1. Build and install `qemu-user-static` package.
1. Install `arch-install-scripts` package.
1. Download and extract the root filesystem for *Raspberry Pi* or *Raspberry Pi 2*:

   ```
   wget http://archlinuxarm.org/os/ArchLinuxARM-rpi-latest.tar.gz   
   bsdtar -xpf ArchLinuxARM-rpi-latest.tar.gz -C archlinux-rpi
   ```

   or

   ```
   wget http://archlinuxarm.org/os/ArchLinuxARM-rpi-2-latest.tar.gz   
   bsdtar -xpf ArchLinuxARM-rpi-2-latest.tar.gz -C archlinux-rpi2
   ```

1. Enable ARM to x86 translation:

   ```
   update-binfmts --enable qemu-arm
   ```
1. Copy the **QEMU** executable:

   ```
    cp /usr/bin/qemu-arm-static archlinux-rpi/usr/bin
   ```

1. Chroot:

   ```
   arch-chroot archlinux-rpi /bin/bash
   ```

1. Install `base-devel` and `distcc` packages:

   ```
   pacman -Suy base-devel distcc
   ```

1. Exit and chroot again as normal `alarm` user:

   ```
   exit
   arch-chroot archlinux-rpi runuser -l alarm
   ```

1. Build your package.

***

See also:

* [QEMU Chroot](https://wiki.archlinux.org/index.php/Raspberry_Pi#QEMU_chroot)
* [Change root](https://wiki.archlinux.org/index.php/Change_root#Change_root)