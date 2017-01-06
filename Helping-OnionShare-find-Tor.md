_These instructions are for OnionShare 1.0, which has not been released yet._

OnionShare does not come with its own version of tor. Instead, you need to have tor running in the background. The simplest option is to just keep Tor Browser open in the background while you use OnionShare, but it's also possible to install tor system-wide and configure OnionShare to use that.

# Using Tor Browser

The simplest way to use OnionShare is to open Tor Browser in the background. [Download it here](https://www.torproject.org/) if you don't already have it. Try using OnionShare, and hopefully this will just work.

Starting with Tor Browser 6.5, OnionShare will need to know exactly where Tor Browser is installed to connect to tor. The automatic settings will try the default location where Tor Browser normally is installed, but if you install your Tor Browser somewhere else, you'll need to tell OnionShare where to find it.

# Using a system tor in Mac OS X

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

 