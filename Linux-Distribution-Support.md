OnionShare uses ephemeral onion services, which requires **tor 0.2.7.1** and **python3-stem 1.4.0**. To use the stealth onion service feature, OnionShare requires **tor 0.2.9.1** and **python3-stem 1.5.0**.

Also, as of version 2.0, OnionShare depends on python3-sha3 (also known as pysha3) in order to support [next-gen onion addresses](https://github.com/micahflee/onionshare/wiki/Legacy-Addresses).

But older Linux distributions don't always have new enough packages. Here's how OnionShare is currently supported.

## Debian 10 (Buster)

Buster comes with **tor 0.3.3.9**, **python3-stem 1.6.0**, and **python3-sha3 1.0.2**, so OnionShare should be fully supported.

## Debian 9 (Stretch)

Stretch comes with **tor 0.2.9.9**, **python3-stem 1.5.3**, so OnionShare is almost fully supported.

If you want to use next-gen .onion addresses in OnionShare 2.0, you will need to also run `pip3 install pysha3`, and use the [TorProject's deb.torproject.org Apt repository](https://www.torproject.org/docs/debian.html.en#ubuntu).

## Debian 8 (Jessie)

Jessie comes with **tor 0.2.5.12** and **python3-stem 1.2.2** -- both are too old for OnionShare to work. However, the jessie-backports repository comes with **tor 0.2.9.9** and **python3-stem 1.4.1b**. Here's how you add jessie-backports and install tor and python3-stem from it (as root):

```sh
echo "deb http://ftp.debian.org/debian jessie-backports main" >> /etc/apt/sources.list.d/backports.list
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

For OnionShare 2.0 and next-gen (v3) .onion addresses, you will also need to `pip3 install pysha3`.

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

## OpenSuSE Leap 15.0

Open a (non-root) terminal window (xterm, kconsole, yakuake) or virtual console (Alt-Ctrl-Fx)

Add additional repositories "obfs4" and "network". The obfs4-obfs4proxy .rpm does not exist in the main SuSE Leap 15.0 repositories. Adding the network repository is optional but recommended as standard SuSE repositories generally contain an older Tor version.

```
sudo zypper addrepo --check --refresh --name "obfs4" http://download.opensuse.org/repositories/home:/hayyan71/openSUSE_Leap_15.0/
sudo zypper addrepo --check --refresh --name "network" http://download.opensuse.org/repositories/network/openSUSE_Leap_15.0/
```

Install dependencies through GUI (System, Yast; Install/Remove Software) or command line (zypper). Accept (automatic) installation of additional dependencies, if any.

```
sudo zypper install git python3-pip python3-Flask python3-qt5 python3-nautilus python3-pytest network:tor obfs4:obfs4-obfs4proxy
```

Install required Python 3 modules not available through SuSE .rpm repositories

```
sudo pip3 install stem
```

Optional: for building/installing the Onionshare .rpm

```
sudo zypper install rpm-build
```

Clone Onionshare git repo from Github

As a normal user (not root): cd ~/(your preferred app/git directory)

```
git clone https://github.com/micahflee/onionshare.git
cd onionshare
```

Optional: build and install Onionshare rpm

```
rm dist/onionshare-*.rpm
./install/build_rpm.sh
sudo rpm -ivf --nodeps --force dist/onionshare-*.rpm
```

Execute onionshare-gui:

Without rpm building/installation:

```
./dev_scripts/onionshare-gui &
```

With rpm building/installation: 

```
onionshare-gui &
```

## Other Linux (RHEL etc)

If you find that certain packages mentioned in the BUILD.md are not present in your repositories (e.g the various Python modules such as flask, stem etc) you should try to install them via pip (assuming you can get Python’s pip installed). You can try pip -r install install/requirements.txt same as macOS.
