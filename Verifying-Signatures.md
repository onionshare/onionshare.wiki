If you are downloading the macOS, Windows, or source package of OnionShare, you should also download the PGP signature to verify the integrity of the package.

## Signing key

macOS, Windows, and source packages are signed by Micah Lee, the core developer, using his PGP key (fingerprint `927F419D7EC82C2F149C1BD1403C2657CD994F73`). You can obtain Micah's PGP key from:

- [Keybase](https://keybase.io/micahflee/pgp_keys.asc?fingerprint=927f419d7ec82c2f149c1bd1403c2657cd994f73)
- [His website](https://micahflee.com/micah.asc)
- Or [the keys.openpgp.org keyserver](https://keys.openpgp.org/vks/v1/by-fingerprint/927F419D7EC82C2F149C1BD1403C2657CD994F73)

In order to verify signatures, you must have GnuPG installed. For macOS you probably want [GPGTools](https://gpgtools.org/), and for Windows you probably want [Gpg4win](https://www.gpg4win.org/).

## Signature files

The signature files (`.asc`) should be linked on the front page of https://onionshare.org, beneath where you downloaded the package. You can also find them listed under https://onionshare.org/dist/, under the relevant version number of your package.

We recommend you use Tor Browser to view the OnionShare via its [.onion address](http://lldan5gahapx5k7iafb3s4ikijc4ni7gx5iywdflkba5y2ezyg6sjgyd.onion) for added integrity. Micah has also [signed the validity of the .onion address](https://onionshare.org/onion.txt).

The signatures, along with the binaries, are also available on the [Github Releases page](https://github.com/micahflee/onionshare/releases).

## Verifying

Once you have imported Micah's key into your keychain, downloaded the binary, and downloaded the `.asc` signature, you can verify the binary via the command line like so:

```
gpg --verify OnionShare-2.2.pkg.asc OnionShare-2.2.pkg
gpg.exe --verify onionshare-2.2-setup.exe.asc onionshare-2.2-setup.exe
```

An expected output might look like this:

```
gpg: Signature made Tue 19 Feb 2019 09:25:28 AM AEDT using RSA key ID CD994F73
gpg: Good signature from "Micah Lee <micah@micahflee.com>"
gpg:                 aka "Micah Lee <micah@firstlook.org>"
gpg:                 aka "Micah Lee <micah@freedom.press>"
gpg:                 aka "Micah Lee <micah.lee@firstlook.org>"
gpg:                 aka "Micah Lee <micah.lee@theintercept.com>"
gpg: WARNING: This key is not certified with a trusted signature!
gpg:          There is no indication that the signature belongs to the owner.
Primary key fingerprint: 927F 419D 7EC8 2C2F 149C  1BD1 403C 2657 CD99 4F73
```

If you don't see 'Good signature from', then there might be a problem with the integrity of the file (malicious or otherwise), and you perhaps should not install the package. (The WARNING shown above, is not a problem with the package: it only means you have not defined any level of 'trust' regarding Micah's PGP key itself.)

If you want to learn more about verifying PGP signatures, guides for [Qubes OS](https://www.qubes-os.org/security/verifying-signatures/) and the [Tor Project](https://2019.www.torproject.org/docs/verifying-signatures.html.en) may be helpful.