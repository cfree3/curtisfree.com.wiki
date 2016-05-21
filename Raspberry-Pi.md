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