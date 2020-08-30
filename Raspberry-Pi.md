## Raspbian

### Configuring `iptables`

* The Debian Wiki has [a good article](https://wiki.debian.org/iptables) on this

### Getting everything up-to-date

As root (`sudo -i`):

```sh
apt-get update
# ...
apt-get dist-upgrade
# ...
apt-get clean
# ...
reboot
```

#### `rpi-update`

The above instructions previously recommended running `rpi-update` before rebooting. However, the latest version of the tool issues this warning:

```
#############################################################
WARNING: 'rpi-update' updates to pre-releases of the linux
kernel tree and Videocore firmware.

'rpi-update' should only be used if there is a specific
reason to do so - for example, a request by a Raspberry Pi
engineer.

DO NOT use 'rpi-update' as part of a regular update process.

##############################################################
```

### Upgrading the OS

#### Wheezy (7) to Jessie (8)

This involves updating the repo list and running `dist-upgrade`. There are helpful guides on [HowtoForge](https://www.howtoforge.com/tutorial/how-to-upgrade-debian-wheezy-to-jessie-stable-release/) and [the Raspberry Pi forums](https://www.raspberrypi.org/forums/viewtopic.php?f=66&t=121880).

#### Jessie (8) to Stretch (9)

There's a [simple guide](https://linuxconfig.org/raspbian-gnu-linux-upgrade-from-jessie-to-raspbian-stretch-9) on LinuxConfig.org. (Their post suggests running both `upgrade` and `dist-upgrade`, but just executing [the latter](https://askubuntu.com/a/226213) does the trick.)

#### Stretch (9) to Buster (10)

There are simple upgrade instructions on [the Raspbian blog post announcing the update](https://www.raspberrypi.org/blog/buster-the-new-version-of-raspbian/).

### Mounting HFS+ volumes

Per [an answer on Ask Ubuntu](https://askubuntu.com/questions/332315/how-to-read-and-write-hfs-journaled-external-hdd-in-ubuntu-without-access-to-os), the `force` option may be required in order to mount an HFS+ volume as read-write (vs. read-only).