_These instructions won't work until OnionShare 0.9.3 is released._

It's simplest to just keep Tor Browser open in the background when you want to use OnionShare. However you can use tor installed system-wide too, if you prefer. Using a system tor is only supported with ephemeral onion services, so you must have tor >= 0.2.7.1 and stem >= 1.3.0 (basically, it won't work in Debian Jessie because its packages are too old). Your `torrc` file must include:

```
SOCKSPort 9050
ControlPort 9051
HashedControlPassword 16:F18E6A9AA162F543605872360CCD81D91973892C62959C4591BBAFDCE4
```

You should, of course, replace the `HashedControlPassword` with your own password. You can generate a password like this:

```sh
$ tor --hash-password "this is my super secure tor control port password"
16:F18E6A9AA162F543605872360CCD81D91973892C62959C4591BBAFDCE4
```

Finally, you need to set some environment variables before running OnionShare, specifying your control port and password. You can, for example, put these in your `~/.bashrc` file.

```sh
export TOR_CONTROL_PORT=9051
export TOR_AUTHENTICATION_PASSWORD="this is my super secure tor control port password"
```

If these environment variables are set when you run OnionShare, it will use them. If they're not set, it will use default settings which work with Tor Browser.