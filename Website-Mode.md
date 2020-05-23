# Website Mode

In the OnionShare main interface, beginning with version 2.2, you can publish a static HTML website as an .onion service with just click.

# What is Website mode?

OnionShare allows you to publish a website as an onion service very quickly. 

When you add an index.html file (along with any static files such as images, CSS etc) and share it under 'Website Mode', then your site will be viewable on the Tor network as an onion service as the actual website itself (not as an OnionShare interface). The onion service will actually render that HTML in Tor Browser just like any other website.

If you don't have an index.html, OnionShare will show a directory listing of your files instead. In directory listing, each file can be opened, and there is no download button for the compressed archive, but instead each individual asset can be right-clicked and downloaded like any other web page asset. You can also navigate within subdirectories and use breadcrumbs to navigate back.

# .onion Website Settings

Publishing a static website with OnionShare will use the same General Settings as used by the other modes, such as the auto-start and auto-stop timers. 

By default, a random user/password pair will be assigned and will be used for HTTP authentication. The username and password will form part of the URL that you provide your users.

If you enable Public Mode, there will be no HTTP authentication (username/password) required.

# How can I make changes to my website once I'm sharing it?

OnionShare does not share your original website files. Instead, it creates a copy of those files in a temporary folder and shares those copies.

If you make changes to the original files, the website won't automatically show those changes. You would have to stop and start the share again to see those changes. Unfortunately, OnionShare uses a random onion address each time you start it, so the address may change.

You can work around that latter issue by enabling persistence (read on to the next section).

Sharing the original files rather than copies, to avoid this inconvenience, may become possible in a future version of OnionShare. It is being tracked in (https://github.com/micahflee/onionshare/issues/1059)[this issue].

# Persisting the onion address across restarts/outages

Remember that your web service is using your local computer as a server. If you Stop sharing, the website will disappear, and the onion URL won't be reused.

If you want to be able to re-start OnionShare and publish the same website under the same onion URL, be sure to enable “Use a persistent address” in the settings – this means that if you close OnionShare and re-open it again (for example, if you have to install updates on the computer and reboot it), the URL will stay the same the next time you start the server. If you don’t use a persistent address, every URL is temporary, and there’s no way to re-use an old URL.

# Content Security Policy

By default, OnionShare adds a Content-Security-Policy header to the onion service. This can interfere with your site functionality, depending on its nature. [Read this page for more information](https://github.com/micahflee/onionshare/wiki/Content-Security-Policy).

# Running in website mode from the command line

It is possible to share a static website via the command line. You have to use the onionshare command with the `--website` flag:

```
onionshare --website /path/to/folder/containing/your/html/site
```