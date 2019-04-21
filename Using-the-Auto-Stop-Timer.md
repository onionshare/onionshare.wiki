OnionShare 1.2 ships with a new feature called the 'auto-stop timer'.

This feature can be enabled in the Settings dialog, and then its configuration options appear in the main window when you are preparing a share.

### Setting the auto-stop timer

When you enable the auto-stop timer, a date/time picker appears on the screen, defaulting to 5 minutes from the current time.

![auto-stop timer date time picker](https://user-images.githubusercontent.com/156128/33498190-52498742-d685-11e7-8efb-66637af06de2.png)

You can use this timer to set a date or time to stop the next share you start.

If you start a share at 10:17:43 AM, and set the timer to stop at 11:30 AM, the timer will stop at 11:30:00 (seconds are rounded off)

### Auto-stopping when only one download is allowed

When the timer runs out, and assuming no-one has yet downloaded the share already, and you had configured OnionShare to ['stop sharing after first download'](https://github.com/micahflee/onionshare/wiki/Configuring-OnionShare#stop-sharing-after-first-download) (the default mode), the running share will stop at that time.

If a user downloads the share before the timer runs out, the share will immediately stop because of the 'stop sharing after first download' setting taking precedence over the timer.

### Auto-stopping when multiple downloads are allowed

If you have configured OnionShare to *not* 'stop sharing after first download', then the share will stay open, and only stop once the timer runs out, even if the share has been downloaded during that time window.

![auto-stop timer finished](https://user-images.githubusercontent.com/156128/33581361-734aac0a-d905-11e7-9374-d8f57dfa5f97.png)

### Auto-stopping when a download is still in progress

If you are sharing large files, and one or more downloads are in progress when the timer runs out, the share will temporarily ignore the timer, and stay open until the user has finished downloading the share, then it will stop immediately afterward.

During this extended window, a message appears in the status bar 'Waiting for download to finish before auto-stopping'.

![Waiting for download to finish before auto-stopping](https://user-images.githubusercontent.com/156128/33581186-b63fff2a-d904-11e7-8cdd-ac6a7e407b8a.png)


### Using the auto-stop timer from the command-line

You can set the timer with the argument ```--auto-stop-timer <int>```, where `<int>` is a number in seconds. 

For example, ```--auto-stop-timer 3600``` will automatically stop the share in 1 hour.