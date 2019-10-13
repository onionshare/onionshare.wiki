## Developer and designer collaboration

OnionShare has a mailing list for developers and and designers to discuss the project. You can subscribe here:
https://lists.riseup.net/www/subscribe/onionshare-dev

It also has an open Keybase team that we use as a chatroom, and also for shared files that aren't part of the Git repository. (It's also an easy way to send end-to-end encrypted direct messages to others in the OnionShare community, like OnionShare addresses.) To use Keybase, you need to download the [Keybase app](https://keybase.io/download) (it's libre software), make an account, and [join this team](https://keybase.io/team/onionshare). Within the app, go to Teams, click "Join a Team", and type "onionshare".

## Getting started

To get started developing for OnionShare, you should clone this repo, and then consult the [BUILD.md](https://github.com/micahflee/onionshare/blob/develop/BUILD.md) page. That page contains the technical instructions and commands necessary to install dependencies, depending on your platform.

## Running OnionShare without making a package

Onionshare comes with some convenient wrapper dev scripts. These make it easy to start the application without first packaging up a binary for it.

The scripts come in two forms: command-line only, and a GUI version.

The scripts can be found within the ```./dev_scripts/``` folder. 

For example, to start the GUI based on the current source code in your working copy:

```
./dev_scripts/onionshare-gui
```

Note that the dev scripts do not support 'bundled tor' mode when running on Windows or macOS. Instead, you should start Tor Browser in the background, or use a system tor. For more info, see [Connecting to Tor](https://github.com/micahflee/onionshare/wiki/Connecting-to-Tor).

If using Debian Jessie, bundled Tor will work if you obtain newer Tor and Stem - see the [Linux Distribution Support](Linux-Distribution-Support) page.

There is also the option to not use Tor at all, by passing the ```--local-only``` flag. When in local-only mode, the web server is instead set up as a simple local server (still bound to 127.0.0.1 and a random high-numbered port) rather than a Hidden Service reachable via the Tor network.

You can use ```--help``` to obtain info on other available flags. 

## Making a package

You can also package up your working version into a bundled app, by running one of the relevant 'build' scripts located in the install directory. For example, on a Mac:

```
./install/build_osx.sh
```

The resulting package is now available in the dist/ subfolder and can be executed as follows:

```
./dist/OnionShare.app/Contents/MacOS/onionshare-gui
```

If you subsequently modify a .py file, re-running the install script will detect the changed file and re-bundle up the necessary bits. Or to completely re-bundle (which on macOS would then mean re-downloading Tor from the Tor Browser DMG), you can remove the dist dir and re-run the script.

See `BUILD.md` for instructions in Windows and macOS.

## Debugging

When developing, it's convenient to add the `--verbose` flag to either the dev script (see above), or as an arg to your packaged version.

```
./dist/OnionShare.app/Contents/MacOS/onionshare-gui --verbose
```

This flag prints a lot of helpful messages to stdout, such as when certain objects are initialized, when events occur (such as buttons clicked, settings saved or reloaded), and flags sent to functions such as starting the onion web-server.

```
user@onionshare:~/git/onionshare$ ./dev_scripts/onionshare --verbose test.txt
OnionShare 2.2 | https://onionshare.org/
[Oct 14 2019 10:08:12] Web.__init__: is_gui=False, mode=share
[Oct 14 2019 10:08:12] Web.generate_static_url_path: new static_url_path is /static_fmbypfbiibbsldwinkt6vmxw3y
[Oct 14 2019 10:08:12] ShareModeWeb.init
[Oct 14 2019 10:08:12] Onion.__init__
[Oct 14 2019 10:08:12] Onion.connect
[Oct 14 2019 10:08:12] Settings.__init__
[Oct 14 2019 10:08:12] Settings.load
[Oct 14 2019 10:08:12] Settings.load: Trying to load /home/user/.config/onionshare/onionshare.json
[Oct 14 2019 10:08:12] Onion.connect: Connected to tor 0.4.1.6
[Oct 14 2019 10:08:12] Settings.load
[Oct 14 2019 10:08:12] Settings.load: Trying to load /home/user/.config/onionshare/onionshare.json
[Oct 14 2019 10:08:12] Web.generate_password: persistent_password=
[Oct 14 2019 10:08:12] Web.generate_password: built random password: "passable-smell"
[Oct 14 2019 10:08:12] OnionShare.__init__
[Oct 14 2019 10:08:12] OnionShare.set_stealth: stealth=False
[Oct 14 2019 10:08:12] OnionShare.start_onion_service
[Oct 14 2019 10:08:12] Onion.start_onion_service
[Oct 14 2019 10:08:12] Settings.load
[Oct 14 2019 10:08:12] Settings.load: Trying to load /home/user/.config/onionshare/onionshare.json
Setting up onion service on port 17626.
[Oct 14 2019 10:08:12] Onion.start_onion_service: key_type=NEW, key_content=ED25519-V3
[Oct 14 2019 10:08:19] Settings.save
[Oct 14 2019 10:08:19] Settings.save: Settings saved in /home/user/.config/onionshare/onionshare.json
Compressing files.
[Oct 14 2019 10:08:19] ShareModeWeb.init
[Oct 14 2019 10:08:19] ShareModeWeb.set_file_info_custom
[Oct 14 2019 10:08:19] ShareModeWeb.build_zipfile_list
[Oct 14 2019 10:08:19] Web.start: port=17626, stay_open=False, public_mode=False, password=passable-smell
 * Running on http://127.0.0.1:17626/ (Press CTRL+C to quit)

Give this address to the recipient:
http://onionshare:passable-smell@mo7ojl7rzp47kcwwaa3svk2rcg6dmyvdk6mifdv5l5fkz52x5javv2yd.onion

Press Ctrl+C to stop the server
```

You can add your own debug messages by implementing the 'log' function from onionshare/common e.g:

```
common.log('OnionShareGui', 'start_server', 'I ran here')
```

This can be useful when learning the chain of events that occur when using the application or the value of certain variables before and after they are manipulated.


## Debugging on Windows

If you want to obtain debug output from the onionshare-gui.exe on Windows, you will need to edit install\pyinstaller.spec and change ```console=False``` to ```console=True```

Then rebuild the EXE with install\build_exe.bat (you may need to comment out the signtool commands in the build_exe.bat as well as the onionshare.nsi files, as per the BUILD.md instructions).

After this, you can run ```onionshare-gui.exe --verbose``` from a cmd.exe to obtain debug output of the running GUI process.

## Writing tests

OnionShare is in the process of implementing QtTest/unittest (for GUI tests), and pytest for actually running these as well as CLI tests.

This is a work in progress. To help out or keep up to date on developments, watch this [ticket](https://github.com/micahflee/onionshare/issues/404).