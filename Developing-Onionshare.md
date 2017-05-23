# Developing Onionshare

To get started developing for Onionshare, you should clone this repo, and then consult the [BUILD.md](https://github.com/micahflee/onionshare/blob/master/BUILD.md) page. That page contains the technical instructions and commands necessary to install dependencies, depending on your platform.

# Running OnionShare without making a package

Onionshare comes with some convenient wrapper dev scripts. These make it easy to start the application without first packaging up a binary for it.

The scripts come in two forms: command-line only, and a GUI version.

The scripts can be found within the ```./dev_scripts/``` folder. 

For example, to start the GUI based on the current source code in your working copy:

```
./dev_scripts/onionshare-gui
```

Note that the dev scripts do not support 'bundled tor' mode when running on Windows or Mac OS. Instead, it's recommended to use the traditional method of starting Tor Browser in the background.

There is also the option to not use Tor at all, by passing the ```--local-only``` flag.

You can use ```--help``` to obtain info on other available flags. 

# Making a package

You can also package up your working version into a bundled app, by running one of the relevant 'build' scripts located in the install directory. For example, on a Mac:

```
./install/build_osx.sh
```

The resulting package is now available in the dist/ subfolder and can be executed as follows:

```
./dist/OnionShare.app/Contents/MacOS/onionshare-gui
```

If you subsequently modify a .py file, re-running the install script will detect the changed file and re-bundle up the necessary bits. Or to completely re-bundle (which on OS X would then mean re-downloading Tor from the Tor Browser dmg), you can remove the dist dir and re-run the script.

# Debugging

When developing, it's convenient to add the --debug flag to either the dev script (see above), or as an arg to your packaged version.

```
./dist/OnionShare.app/Contents/MacOS/onionshare-gui --debug
```

This flag prints a lot of helpful messages to stdout, such as when certain objects are initialised, when events occur (such as buttons clicked, settings saved or reloaded), and flags sent to functions such as starting the onion web server.

You can add your own debug messages by implementing the 'log' function from onionshare/common e.g:

```
common.log('OnionShareGui', 'start_server', 'I ran here')
```

This can be useful when learning the chain of events that occur when using the application or the value of certain variables before and after they are manipulated.