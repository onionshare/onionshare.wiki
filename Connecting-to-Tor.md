_These instructions are for OnionShare 1.0, which has not been released yet._

OnionShare does not come with its own version of tor. Instead, you need to have tor running in the background. The simplest option is to just keep Tor Browser open in the background while you use OnionShare, but it's also possible to install tor system-wide and configure OnionShare to use that.

# Using Tor Browser

The simplest way to use OnionShare is to open Tor Browser in the background. [Download it here](https://www.torproject.org/) if you don't already have it. Try using OnionShare, and hopefully this will just work. If it works, you can ignore the rest of this document.

## Tor Browser 6.5+ in Mac OS X, in a non-default location

Starting with Tor Browser 6.5, OnionShare will need to know exactly where Tor Browser is installed to connect to tor. The automatic settings will try the default location where Tor Browser normally is installed (in `/Applications`), but if you install your Tor Browser somewhere else, you'll need to tell OnionShare where to find your Tor Browser data.

Open OnionShare. In the menu bar, click OnionShare > Preferences. Under "How should I connect to Tor?" choose "Connect using socket file", and set the socket file to be `/Users/user/Desktop/TorBrowser-Data/Tor/control.socket` (but change the `/Users/user/Desktop` part to where your `TorBrowser-Data` folder is). Under "Tor authentication options" choose "No authentication, or cookie authentication". Click the "Test Settings" button. If all goes well, you should see successfully connect to tor.

![](https://raw.githubusercontent.com/wiki/micahflee/onionshare/images/tor-torbrowser-custom-location-osx.png)

# Using a system Tor

If you don't want to always have to worry about Tor Browser being open in the background while you're using OnionShare, you can install tor system-wide and use that instead. You'll need to configure OnionShare so that it knows how to connect to your system tor.

(If your tor is older than `0.2.7.1` it won't support ephemeral onion services, and if it's older than `0.2.9.8` it won't support stealth onion services. I recommend you always run the latest stable version of tor, as opposed to old versions that might be in your operating system's package repository.)

Here are instructions for different operating systems:

## Using a system Tor in Windows

This is fairly advanced. You'll need to know how edit plaintext files and do stuff as an administrator.

Download the Tor Expert Bundle for Windows. You can get the latest version from [here](https://www.torproject.org/download/download.html.en) (expand Microsoft Windows, and the Expert Bundle is right below Tor Browser). Extract the zip file, and copy the extracted folder to `C:\Program Files (x86)\`, and rename the folder to `tor-win32`, so that inside that folder is the `Data` and `Tor` folders.

Make up a control port password. I'm going to use `comprised stumble rummage work avenging construct volatile` as my password. Now open a command prompt as an administrator, and use `tor.exe --hash-password` to generate a hash of your password. For example:

```cmd
cd "C:\Program Files (x86)\tor-win32\Tor"
tor.exe --hash-password "comprised stumble rummage work avenging construct volatile"
```

The hashed password output is displayed after some warnings (which you can ignore). In my case, it was `16:00322E903D96DE986058BB9ABDA91E010D7A863768635AC38E213FDBEF`.

Now create a new text file at `C:\Program Files (x86)\tor-win32\torrc` and put this in it, replacing the `HashedControlPassword` with the one you just generated:

```
ControlPort 9051
HashedControlPassword 16:00322E903D96DE986058BB9ABDA91E010D7A863768635AC38E213FDBEF
```

In your administrator command prompt, install tor as a service using the appropriate `torrc` file you just created (see [here](https://www.torproject.org/docs/faq.html.en#NTService) for more information on doing this). Like this:

```cmd
tor.exe --service install -options -f "C:\Program Files (x86)\tor-win32\torrc"
```

You're now running a system Tor in Windows!

Open OnionShare. Click File > Settings. Under "How should I connect to Tor?" choose "Connect using control port", and set the control port host to `127.0.0.1` and the port to `9051`. Under "Tor authentication options" choose "Password" and set the password to your password, in my case `comprised stumble rummage work avenging construct volatile`. Click the "Test Settings" button. If all goes well, you should see successfully connect to tor.

![](https://raw.githubusercontent.com/wiki/micahflee/onionshare/images/tor-systemtor-windows-control-port-password.png)

## Using a system Tor in Mac OS X

First, install [Homebrew](http://brew.sh/) if you don't already have it. Then, install tor:

```sh
brew install tor
```

Now configure tor to allow connections from OnionShare:

```sh
mkdir -p /usr/local/var/run/tor
chmod 700 /usr/local/var/run/tor
echo 'SOCKSPort 9050' >> /usr/local/etc/tor/torrc
echo 'ControlPort unix:"/usr/local/var/run/tor/control.socket"' >> /usr/local/etc/tor/torrc
```

And start the system tor service:

```sh
brew services start tor
```

Now open OnionShare. In the menu bar, click OnionShare > Preferences. Under "How should I connect to Tor?" choose "Connect using socket file", and set the socket file to be `/usr/local/var/run/tor/control.socket`. Under "Tor authentication options" choose "No authentication, or cookie authentication". Click the "Test Settings" button. If all goes well, you should see successfully connect to tor.

![](https://raw.githubusercontent.com/wiki/micahflee/onionshare/images/tor-systemtor-osx.png)

## Using a system Tor in Linux

First, install the tor package. If you're using Debian, Ubuntu, or a similar Linux distro, I recommend you use Tor Project's [official repository](https://www.torproject.org/docs/debian.html.en). For example, in Ubuntu 16.04:

```sh
sudo su -c "echo 'deb http://deb.torproject.org/torproject.org xenial main' > /etc/apt/sources.list.d/torproject.list"
gpg --keyserver keys.gnupg.net --recv A3C4F0F979CAA22CDBA8F512EE8CBC9E886DDD89
gpg --export A3C4F0F979CAA22CDBA8F512EE8CBC9E886DDD89 | sudo apt-key add -
sudo apt-get update
sudo apt-get install -y tor deb.torproject.org-keyring
```

Now, there are a few different ways to proceed. You can add your user to the group that runs the tor process (in the case of Debian and Ubuntu, `debian-tor`) and configure OnionShare to connect to your system tor's control socket file. Or you can edit your `/etc/tor/torrc` file to listen on a control port, and set a control port password. Either one of them works, and the choice is yours, but the former is simpler.

### Adding your user to the debian-tor group

Add your user to the `debian-tor` group by running this command (replace `username` with your actual username):

```sh
sudo usermod -a -G debian-tor username
```

Now close all your programs and log out of your desktop environment. Log back in, and open OnionShare. Click File > Settings. Under "How should I connect to Tor?" choose "Connect using socket file", and set the socket file to be `/var/run/tor/control`. Under "Tor authentication options" choose "No authentication, or cookie authentication". Click the "Test Settings" button. If all goes well, you should see successfully connect to tor.

![](https://raw.githubusercontent.com/wiki/micahflee/onionshare/images/tor-systemtor-linux-socket-file.png)

### Using the control port with a password

First, make up a control port password. I'm going to use `saturate observant glancing mannish dictator disinfect opt` as my password. Now use `tor --hash-password` to generate a hash of your password. For example:

```sh
$ tor --hash-password "saturate observant glancing mannish dictator disinfect opt"
16:B9E57FABDF79AABF60B916584EB4BF6AE87D779F753945AB8710925675
```

Edit `/etc/tor/torrc`, and make sure you've enabled the control port, and you have set the password hash:

```
ControlPort 9051
HashedControlPassword 16:B9E57FABDF79AABF60B916584EB4BF6AE87D779F753945AB8710925675
```

Now restart tor:

```sh
sudo systemctl restart tor.service
```

Open OnionShare. Click File > Settings. Under "How should I connect to Tor?" choose "Connect using control port", and set the control port host to `127.0.0.1` and the port to `9051`. Under "Tor authentication options" choose "Password" and set the password to your password, in my case `saturate observant glancing mannish dictator disinfect opt`. Click the "Test Settings" button. If all goes well, you should see successfully connect to tor.

![](https://raw.githubusercontent.com/wiki/micahflee/onionshare/images/tor-systemtor-linux-control-port-password.png)