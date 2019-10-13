# Website Mode

In the OnionShare main interface, beginning with version 2.2, you can publish a static HTML website as an .onion service with just click.

# What is Website mode?

OnionShare allows you to publish a website as an onion service very quickly. 

When you add an index.html file, and/or any collection of static assets OnionShare creates an onion service and make it available on the Tor network.

Onion services are an excellent way to offer to your users a secure browsing experience. If you want to learn more about how Onion services work, go [here https://2019.www.torproject.org/docs/onion-services.html.en].

If you don't have an index.html, OnionShare will show a directory listing of your assets instead. In directory listing, each file can be opened, and there is no download button for the compressed archive, but a single download link for each file. You can also navigate within subdirectories and use breadcrumbs to navigate back.

# .onion Website Settings

Publishing a static website with OnionShare will use the same General Settings as used by the other modes, such as the auto-start and auto-stop timers. 

By default, a random user/password pair will be assigned and will be used for HTTP authentication. The username and password will form part of the URL that you provide your users.

If you enable Public Mode, there will be no HTTP authentication (username/password) required.

# Persisting the onion address across restarts/outages

Remember that your web service is using your local computer as a server. If you Stop sharing, the website will disappear, and the onion URL won't be reused.

If you want to be able to re-start OnionShare and publish the same website under the same onion URL, be sure to enable “Use a persistent address” in the settings – this means that if you close OnionShare and re-open it again (for example, if you have to install updates on the computer and reboot it), the URL will stay the same the next time you start the server. If you don’t use a persistent address, every URL is temporary, and there’s no way to re-use an old URL.