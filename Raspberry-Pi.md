## Raspbian

### Configuring `iptables`

* The Debian Wiki has [a good article](https://wiki.debian.org/iptables) on this

### Running [CrashPlan](https://www.code42.com/crashplan/)

* Mel Grubb has published [_the_ guide](https://melgrubb.com/2014/08/01/raspberry-pi-home-server-part-10-crashplan/) for running CrashPlan on a Pi
* Setup (and monitoring, later) [can be performed remotely](https://support.code42.com/CrashPlan/4/Configuring/Using_CrashPlan_On_A_Headless_Computer)

### Getting everything up-to-date

As root (`sudo -i`):

```sh
apt-get update
# ...
apt-get dist-upgrade
# ...
apt-get clean
# ...
rpi-update
# ...
reboot
```

### Upgrading the OS

#### Wheezy (7) to Jessie (8)

This involves updating the repo list and running `dist-upgrade`. There are helpful guides on [HowtoForge](https://www.howtoforge.com/tutorial/how-to-upgrade-debian-wheezy-to-jessie-stable-release/) and [the Raspberry Pi forums](https://www.raspberrypi.org/forums/viewtopic.php?f=66&t=121880).

#### Jessie (8) to Stretch (9)

There's a [simple guide](https://linuxconfig.org/raspbian-gnu-linux-upgrade-from-jessie-to-raspbian-stretch-9) on LinuxConfig.org. (Their post suggests running both `upgrade` and `dist-upgrade`, but just executing [the latter](https://askubuntu.com/a/226213) does the trick.)