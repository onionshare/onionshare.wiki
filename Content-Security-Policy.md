## What is the Content-Security-Policy header?

OnionShare, by default, sets a Content Security Policy (CSP) header in order to make sure third party content cannot be loaded by the Tor Browser when viewing an OnionShare page. Only assets which are local to the OnionShare service can be loaded.

You can read more about the Content Security Policy header and standard [here](https://en.wikipedia.org/wiki/Content_Security_Policy)

## Website Mode and the CSP header

In OnionShare 2.2 and above, there is a feature called Website Mode. This allows you to share a flat HTML website with OnionShare and have it render as a website, rather than as a list of files to download.

The Content Security Policy is enabled by default.

If your website happens to rely on third party assets such as javascript libraries, CDNs for images etc, then your website might not load correctly when shared via OnionShare.

You can fix this by checking the box 'Disable Content Security Policy header' in the OnionShare settings, before you share your website. This will remove the entire Content-Security-Policy header from your share.

## Security risk

Be aware that disabling the Content-Security-Policy header, may expose your browsing users to attacks from third party services, if your third party assets are or become malicious (or if the user's browser gets hacked into loading malicious data when viewing websites either way, such as via malicious plugins). Wherever possible, we recommend that you leave the Content-Security-Policy header enabled, and only disable it if you cannot get your site to load correctly in Website Mode for CSP enforcement reasons.