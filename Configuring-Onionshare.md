# Onionshare settings

It is possible to configure various Onionshare settings to suit your needs.

As of Onionshare 1.1, you can access Settings by clicking on the 'cog' icon in the bottom right corner of the Onionshare application.

Some of the settings are described below.

## Sharing Options

### Stop sharing after first download

If this setting is checked (enabled), then the Onion Hidden Service will stop automatically once the user has started downloading your share for the first time.

If you need to share your file with several users or allow the user to download it more than once in one sitting, you should uncheck (disable) this setting.

This setting is enabled by default.

### Show desktop notifications

If this setting is checked, the sender will receive a desktop notification (e.g pop-up or systray bubble) when a user commences or completes a download.

This can be convenient if you don't wish to watch the Onionshare application's status bar itself and move on to other tasks, but wish to be notified when the user starts the download process.

If you don't wish to receive desktop notifications, you should uncheck this setting.

This setting is enabled by default.

## Stealth (advanced)

### Create stealth onion services

If you want to use stealth onion services, you should enable this setting. For more information on Stealth Onion Services, please visit [this page](Stealth-Onion-Services).

This setting is disabled by default.

## Check for Updates

### Notify me when updates are available

If this setting is checked, Windows and Mac OS users will receive notifications when a new version of Onionshare is available. You may also click the 'Check For Updates' button to force a check.

This setting is not shown for Linux users. Instead, Linux users should rely on their package management system (e.g apt) to periodically pull new versions of Onionshare from the repository.

## How should Onionshare connect to Tor?

Several options exist for obtaining a Tor connection:

*  Use Tor that is bundled with OnionShare
*  Attempt automatic configuration with Tor Browser
*  Connect using (Tor) control port
*  Connect using (Tor) socket file

From version 1.1, 'Use Tor that is bundled with Onionshare' is usually the easiest and most convenient setting, because it requires no further action from the user to set up.

For more information on the other options available, please visit [this page](Connecting-to-Tor).

# FAQ

## Why can't I click the Settings icon?

You cannot click or modify the settings if you have an active share running.

Stop the share and then you will be able to modify the settings. 

Once you have saved the settings, you can start a new share.

## Where are the settings stored?

The settings are stored in a JSON file on your computer. When you click 'Save' in the settings dialog, the settings are re-written to the JSON file and Onionshare reloads its settings from that file.

If you have changed the Tor connection method, then clicking Save will also 'reboot' the Onion service by reconnecting to Tor.

The location of the JSON file varies depending on your Operating System:

### Linux

In ~/.config/onionshare/onionshare.json

### Mac OS

In ~/Library/Application Support/Onionshare/onionshare.json

### Windows

In %APPDATA%\Onionshare\onionshare.json

%APPDATA% is usually located in C:\Users\<your user name>\AppData


**NOTE:** You should never have to manually edit the json file directly. This information is provided only for advanced or curious users.