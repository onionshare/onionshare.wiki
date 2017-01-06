_These instructions are for OnionShare 1.0, which has not been released yet._

OnionShare does not come with its own version of tor. Instead, you need to have tor running in the background. The simplest option is to just keep Tor Browser open in the background while you use OnionShare, but it's also possible to install tor system-wide and configure OnionShare to use that.

# Using Tor Browser

The simplest way to use OnionShare is to open Tor Browser in the background. [Download it here](https://www.torproject.org/) if you don't already have it. Try using OnionShare, and hopefully this will just work.

Starting with Tor Browser 6.5, OnionShare will need to know exactly where Tor Browser is installed to connect to tor. The automatic settings will try the default location where Tor Browser normally is installed, but if you install your Tor Browser somewhere else, you'll need to tell OnionShare where to find it.

## Tor Browser 6.5+ in Mac OS X, in a non-default location

If you install Tor Browser in your `/Applications` folder, OnionShare should just work. But if you install it in a custom location, such as on your desktop, you'll need to configure OnionShare to know where to look for your Tor Browser data.

For this example, I'm assuming that Tor Browser is installed at `/Users/user/Desktop/TorBrowser`. When you run Tor Browser from a custom location, it creates a folder called `TorBrowser-Data` in the same folder as your `TorBrowser` folder -- in this case, `/Users/user/Desktop/TorBrowser-Data`. This data folder contains a socket file that OnionShare needs to use to connect to tor.

Open OnionShare. In the menu bar, click OnionShare > Preferences. Under "How should I connect to Tor?" choose "Connect using socket file", and set the socket file to be `/Users/user/Desktop/TorBrowser-Data/Tor/control.socket` (but change the `/Users/user/Desktop` part to where your `TorBrowser-Data` folder is). Under "Tor authentication options" choose "No authentication, or cookie authentication". Click the "Test Settings" button. If all goes well, you should see successfully connect to tor.

![](https://raw.githubusercontent.com/wiki/micahflee/onionshare/images/tor-torbrowser-custom-location-osx.png)

## Tor Browser 6.5+ in Windows

## Tor Browser 6.5+ in Linux

# Using a system tor

If you don't want to always have to worry about Tor Browser being open in the background while you're using OnionShare, you install tor system-wide and use that instead. You'll need to configure OnionShare so that it knows how to connect to your system tor.

Here are instructions for different operating systems

## Using a system tor in Mac OS X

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

## Using a system tor in Windows

## Using a system tor in Linux
