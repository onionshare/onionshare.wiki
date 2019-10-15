To install Onionshare, please visit the [official website](https://onionshare.org/).

### Windows and Mac OS
The [Onionshare website](https://onionshare.org/) always shows the latest available release for Windows and Mac, and links to downloadable packages. They are always signed by the developer 'Micah Lee', using a valid developer certificate.

You can find older versions of OnionShare at https://onionshare.org/dist/

### Ubuntu
On Ubuntu, open a terminal and type:

```
sudo add-apt-repository ppa:micahflee/ppa
sudo apt-get update
sudo apt-get install onionshare
```

#### Problem installing due to python3-flask-httpauth package dependency?

If you see this error:

```
The following packages have unmet dependencies: onionshare : 
Depends: python3-flask-httpauth, but it is not installable 
E: failed to correct problems, you have held broken packages.
```

..it's because your version of Ubuntu does not have the python3-flask-httpauth package available.

To work around it, we recommend using the OnionShare version directly from git and installing the dependencies using Pip, instead of installing the OnionShare deb package:

```
git clone https://github.com/micahflee/onionshare.git
cd onionshare
git checkout tags/v2.2
python3 -m venv venv
. venv/bin/activate
pip3 install -r install/requirements.txt
./dev_scripts/onionshare-gui
```

### Fedora
On Fedora, install from Software or open a terminal and type:

```
sudo dnf install onionshare
```

### Other Linux
OnionShare may be available in your operating system's package manager:

[![Packaging status](https://repology.org/badge/vertical-allrepos/onionshare.svg)](https://repology.org/metapackage/onionshare/versions)

Follow [these build instructions](https://github.com/micahflee/onionshare/blob/master/BUILD.md#linux) to install build from the source code.

You may also need to check the [Linux Distribution Support](https://github.com/micahflee/onionshare/wiki/Linux-Distribution-Support) document for help with your specific Linux distro's release and dependent packages.