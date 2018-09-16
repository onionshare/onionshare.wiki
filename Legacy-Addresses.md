In the OnionShare Settings interface, beginning with version 2.0 and onward, there is a checkbox 'Use legacy addresses'.

## What is 'legacy' .onion?

'Legacy' refers to the older and shorter style of .onion addresses which are 16 characters in length and use RSA 1024 bit encryption.

Sometimes this version of an .onion address is referred to as a 'v2' onion address.

## What's the new .onion format, and why is it better?

In 2018, Tor officially released the successor to v2 addresses which are commonly referred to as either 'v3', 'prop224' or 'next-gen' onion services.

The new addresses are much longer (56 characters in length) and the underlying technology also uses much stronger encryption. There are also other significant improvements that add security and safety for onion service operators and those visiting those services.

You can find out more about next-gen .onions on [the Tor wiki](https://trac.torproject.org/projects/tor/wiki/doc/NextGenOnions).

## Which version does OnionShare use?

As of OnionShare 2.0, v3 addresses are used by default if the version of Tor in use supports them. If your version of Tor is too old, OnionShare will fall back to using legacy addresses. 

You can also check the box 'Use legacy addresses' to force the legacy mode if for some reason you don't want to use the next-gen address format.

## Why is the legacy mode enabled and grayed out in Settings?

At the time of writing, the next-gen .onion service is not stable when used in conjunction with [Persistent mode](https://github.com/micahflee/onionshare/wiki/Using-a-Persistent-URL) (re-usable addresses).

Also, [Stealth Mode]((https://github.com/micahflee/onionshare/wiki/Stealth-Onion-Services)) is not yet supported with next-gen addresses.

For this reason, if you choose to use Persistent or Stealth Mode, you implicitly force Legacy mode on, and that cannot be turned off until both Persistent and Stealth mode are disabled.