# Documentation has moved

Please visit https://docs.onionshare.org to find the updated (and translated!) documentation.

However, it will display the OnionShare URL (and the HidServAuth if you are using [Stealth Mode](https://github.com/micahflee/onionshare/wiki/Stealth-Onion-Services)) in advance, so that you are able to communicate the URL to your contact before the share starts.

A countdown timer will also appear on the screen showing how much time is remaining before the share starts.

Once the timer has run out, the service will automatically start.

# What if I want to cancel the scheduled share?

You can click the green button to cancel a scheduled share from starting. Or, you can close OnionShare altogether. Note that if your OnionShare address is not [configured to be Persistent](https://github.com/micahflee/onionshare/wiki/Using-a-Persistent-URL), then the address will be different next time.


# What is the use case?

You may be planning to share something with another person at a specific time.

Another use case is what is sometimes referred to as a "Dead Man's Switch" - where, as a sort of whistleblower's insurance policy, you can schedule a leak to be shared should anything happen to you. So long as nothing happens to you, you are able to manually cancel the share from starting. You can [read about dead man switches elsewhere](https://en.wikipedia.org/wiki/Dead_man%27s_switch#Software).

# Sharing in a precise time window with auto-start and auto-stop

You can enable both the auto-start and [auto-stop-timer](https://github.com/micahflee/onionshare/wiki/Using-the-Auto-Stop-Timer) settings in order to make available a share for a very precise fixed time. You can schedule the share to start at, say, 3:00PM, and automatically stop at 4:30PM.

Remember that if your OnionShare is configured to automatically stop after the first download of a Share Mode share, the share may still stop before the auto-stop time.

# Command line use

The auto-start feature, same as the auto-stop feature, is available as a command line flag, with the flag `--auto-stop-timer <int>`, where `<int>` is a value in seconds.

For example, `--auto-start-timer 3600` will automatically start the share in 1 hour.