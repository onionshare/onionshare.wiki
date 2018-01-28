OnionShare uses ephemeral onion services, which requires **tor 0.2.7.1** and **python3-stem 1.4.0**. To use the stealth onion service feature, OnionShare requires **tor 0.2.9.1** and **python3-stem 1.5.0**.

But older Linux distributions don't always have new enough packages. Here's how OnionShare is currently supported.

## Debian 9 (Stretch)

Stretch comes with **tor 0.2.9.9** and **python3-stem 1.5.3**, so OnionShare is fully supported.

## Debian 8 (Jessie)

Jessie comes with **tor 0.2.5.12** and **python3-stem 1.2.2** -- both are too old for OnionShare to work. However, the jessie-backports repository comes with **tor 0.2.9.9** and **python3-stem 1.4.1b**. Here's how you add jessie-backports and install tor and python3-stem from it (as root):

```sh
echo deb http://ftp.debian.org/debian jessie-backports main >> /etc/apt/sources.list
apt update
apt install -t jessie-backports tor python3-stem
```

So in Jessie with jessie-backports, you get ephemeral onion services, but you need a newer version of python3-stem for stealth onion services to work.

As an alternative to jessie-backports, you can obtain a newer version of Tor from Tor Project's own Debian repository, and fetch stem via pip (if you have python3-pip installed):

```
echo "deb http://deb.torproject.org/torproject.org jessie main" | sudo tee -a /etc/apt/sources.list.d/torproject.list
gpg --keyserver keys.gnupg.net --recv A3C4F0F979CAA22CDBA8F512EE8CBC9E886DDD89
gpg --export A3C4F0F979CAA22CDBA8F512EE8CBC9E886DDD89 | sudo apt-key add -
sudo apt-get update
sudo apt-get install -y tor python3-pip
sudo pip3 install stem
```

## Ubuntu 17.04 (Zesty)

Zesty comes with **tor 0.2.9.9** and **python3-stem 1.5.3**, so OnionShare is fully supported.

## Ubuntu 16.10 (Yakkety)

Yakkety comes with **tor 0.2.8.8** and **python3-stem 1.4.1b**. So you get ephemeral onion services, but you need a newer version of python3-stem for stealth onion services to work.

## Ubuntu 16.04 LTS (Xenial)

Xenial comes with **tor 0.2.7.6** and **python3-stem 1.4.1b**. So you get ephemeral onion services, but you need a newer version of python3-stem for stealth onion services to work.

## Ubuntu 14.04 LTS (Trusty)

Like Debian 8, you can depend on Tor Project's own Debian repositories, and install newer Stem via pip3.

```
echo "deb http://deb.torproject.org/torproject.org trusty main" | sudo tee -a /etc/apt/sources.list.d/torproject.list
gpg --keyserver keys.gnupg.net --recv A3C4F0F979CAA22CDBA8F512EE8CBC9E886DDD89
gpg --export A3C4F0F979CAA22CDBA8F512EE8CBC9E886DDD89 | sudo apt-key add -
sudo apt-get update
sudo apt-get install -y tor python3-pip
sudo pip3 install stem stdeb
```

Now you should proceed per the Linux section of the [BUILD.md](https://github.com/micahflee/onionshare/blob/master/BUILD.md), but don't worry about installing ```python3-stem``` or ```python3-stdeb``` (because you fetched a newer version via pip3 above). If you intend on making a .deb package, you *will* have to install python3-stem to satisfy the hard-coded dependency, but your system should still use the newer stem installed via pip3 anyway.

## Other Linux (RHEL etc)

If you find that certain packages mentioned in the BUILD.md are not present in your repositories (e.g the various Python modules such as flask, stem etc) you should try to install them via pip (assuming you can get Python’s pip installed). You can try pip -r install install/requirements.txt same as macOS.
