In the OnionShare Settings interface, beginning with version 2.0 and onward, there is a checkbox 'Public mode'.

## What is Public Mode?

By default, OnionShare adds a random path to the end of the share, commonly referred to as a '[slug](https://en.wikipedia.org/wiki/Clean_URL#Slug)'.

The slug can protect against someone guessing the .onion address of your share, because they would also need to guess the slug as well. This is especially important when using [Legacy Addresses](https://github.com/micahflee/onionshare/wiki/Legacy-Addresses), because those carry a certain (albeit minimal) degree of risk that they can be discovered by malicious nodes in the Tor network known as HSDirs. Next-gen onions don't suffer from this problem.

## When would I want to use Public Mode?

If someone attempts to guess the slug many times, OnionShare will interpret this as an attack and shut down the service.

This can be a problem if your share was *meant* to be known by many people. For example, you have intended on starting a 'public' share and communicating it freely to the world, perhaps via social media or some other announcement.

Without public mode, an attacker could then deliberately try false slugs in order to cause a Denial of Service and shutdown your public share.

If you want your share to be public and not capable of being shut down by incorrect guesses of the slug, or you just don't want to have to use a slug at all, then you should enable Public Mode.

## Things you should know

Enabling Public Mode will remove the slug for both the 'Share' and 'Receive' mode.