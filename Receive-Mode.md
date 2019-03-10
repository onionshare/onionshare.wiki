'Receive Mode' is a new feature as of OnionShare 2. You can use Receive Mode by clicking the 'Receive' tab (to the right of 'Share') when you open OnionShare. 

# What does Receive Mode do?

Receive Mode lets people upload files _to_ your OnionShare via Tor Browser, instead of the default and traditional mode of sharing files _from_ your OnionShare, to users using Tor Browser.

In Receive Mode, you start an Onion service and communicate the resulting address to your contact. That contact loads the address in Tor Browser and is able to upload files using a form on the page, which arrive on your computer running OnionShare.

# What is the use case?

Receive Mode is useful if you want to receive files from others instead of sending them your files. 

A good example might be a journalist who wishes to receive documents from a (perhaps anonymous) source, or at least, in a secure fashion. Of course, for the ultimate in security, we recommend using [SecureDrop](https://securedrop.org/), as it has more robust defenses, more sophisticated workflows, and is designed to defend both the source and the journalist against certain threats.

Another example might be simply to have a Dropbox-like service for yourself, uploading files from a remote location securely, without relying on a third party like Dropbox or Google Drive.

# Where do the files go?

OnionShare will create a directory, by default called 'OnionShare', on your hard drive, in order to store the files. This should be a subdirectory of your user's home directory.

You can change the location of this directory in the OnionShare settings, under the section 'Receiving settings'.

A user can upload multiple files at once. Each upload request creates its own subdirectory based on the current time (down to the second).

# Is this safe?

It depends. A malicious user (or even an unwitting user) could upload malicious files to your computer. OnionShare does not add any safety mechanisms to protect your system from malicious files.

Only open files from people you trust, or if you have reason to think the file is safe to open (e.g perhaps you're sending yourself some files). 

For safety, check the file with a virus scanner, and/or copy the file to a USB stick and open it in a live OS such as [Tails](https://tails.boum.org); or if you use [QubesOS](https://qubes-os.org), you can open them in a DisposableVM.

# How do I stop Receive Mode?

Receive mode stays running until you click 'Stop' in OnionShare, or close OnionShare altogether.

You can also use the [Auto-Stop Timer](https://github.com/micahflee/onionshare/wiki/Using-the-Auto-Stop-Timer) feature to automatically stop the service at a certain time.

Receive Mode does not automatically stop after an upload is received (unlike in Share Mode, which by default stops after a user downloads a share).

# Large uploads get stuck at around 99%

As at March 2019, there is a bug in Mozilla Firefox, which Tor Browser is based on. When Javascript is disabled, and when the NoScript extension is operating with default settings (it is shipped with Tor Browser), this currently affects large uploads from being sent. This bug is not OnionShare specific, it also affects other projects such as SecureDrop, or in theory, any HTML form being used in Tor Browser to send large files.

There are two workarounds:

1) Use 'Standard' security mode in Tor Browser, which allows Javascript. This will make the files send over Ajax, which avoids this bug, but has the downside of allowing Javascript execution in the browser.

2) Disable 'Sanitize cross-site suspicious requests' in the NoScript extension's 'Advanced' settings tab, then upload the files.

See the bug report https://github.com/micahflee/onionshare/issues/899 for more information.

# Tips for running Receive Mode

## Public Mode

If you intend on advertising your OnionShare URL in Receive Mode, for instance on Twitter or on your website, it's recommended to use [Public Mode](https://github.com/micahflee/onionshare/wiki/Public-Mode) (configurable in the Settings). 

Public Mode will remove the suffixed 'slug' from the address (since the slug is only there to try and make it harder to 'guess' access to your OnionShare service). 

It will also remove the default rate-limiting protection which would otherwise disable your service after 20 requests that resulted in a '404 not found'. Otherwise, malicious users could cause a Denial of Service by deliberately making many 404 requests, denying the availability of the service to your other users.

## Persistent Mode

Again, if you intend on advertising your OnionShare Receive Mode as a long-lived service, you would do well to enable [Persistent Mode](https://github.com/micahflee/onionshare/wiki/Using-a-Persistent-URL). This will make sure that your OnionShare address remains the same even after you restart OnionShare or your computer. By default, each time OnionShare starts a service, the address is different.

## Use SecureDrop if your threat model requires it

As mentioned above, OnionShare in Receive Mode is a sort of 'SecureDrop Lite,' or a personal dropbox. It lacks some of the rigorous safeguards and workflows that suit journalistic use, which SecureDrop offers (albeit with a steeper learning curve). If you or your source require greater level of safety, consider using SecureDrop instead.

## Use v3 (next-gen) onion addresses if possible

The next-gen or 'v3' onion addresses, which are characterised by their longer length, are more secure both in terms of the end-to-end encryption used, as well as being 'unguessable' on the Tor network, if you want to keep your Onion address secret. If the version of Tor that OnionShare is using is 0.3.5.7 or higher, then next-gen addresses are used unless 'Legacy' mode is switched on.

Since Receive Mode is somewhat 'unsafer' than Share Mode for the user running OnionShare (in terms of receiving files), v3 addresses add some degree of security against malicious users.

[Read more about next-gen and 'legacy' addresses](https://github.com/micahflee/onionshare/wiki/Legacy-Addresses).