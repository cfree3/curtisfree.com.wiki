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
rpi-update
# ...
reboot
```