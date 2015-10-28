On a PC witch **ArchLinux** or **Manjaro** installed:

1. Build and install `binfmt-support` package.
2. Build and install `qemu-user-static` package.
3. Install `arch-install-scripts` package.
4. Download and extract the root filesystem for *Raspberry Pi* or *Raspberry Pi 2*:

   ```
   wget http://archlinuxarm.org/os/ArchLinuxARM-rpi-latest.tar.gz   
   bsdtar -xpf ArchLinuxARM-rpi-latest.tar.gz -C archlinux-rpi
   ```

   or

   ```
   wget http://archlinuxarm.org/os/ArchLinuxARM-rpi-2-latest.tar.gz   
   bsdtar -xpf ArchLinuxARM-rpi-2-latest.tar.gz -C archlinux-rpi2
   ```

5. Copy the **QEMU** executable:

   ```
    cp /usr/bin/qemu-arm-static archlinux-rpi/usr/bin
   ```

6. Chroot:

   ```
   arch-chroot archlinux-rpi /bin/bash
   ```

7. Install `base-devel` and `distcc` packages:

   ```
   pacman -Suy base-devel distcc
   ```

8. Exit and chroot again as normal `alarm` user:

   ```
   exit
   arch-chroot archlinux-rpi runuser -l alarm
   ```

9. Build your package.


See also:

* [QEMU Chroot](https://wiki.archlinux.org/index.php/Raspberry_Pi#QEMU_chroot)
* [Change root](https://wiki.archlinux.org/index.php/Change_root#Change_root)