# Remote Debugging Javascript & HTML
The Extensions API embeds a webpage and runs a Chromium based browser inside of Tableau. Luckily, developers are able to debug this web browser using Chromium's remote debugging abilities.

## Setup
### Tableau
* Inside Tableau desktop, drag out an extension onto a dashboard.
* Find the dropdown caret in the upper left or right corner of the extension control
* After enabling debugging, click Reload to reinitialize the browser.

![Enable and reload](http://g.recordit.co/TcNTYA9566.gif)

Once you've done these steps, debugging will be enabled for all extensions until it's turned off.

### Chromium Browser
In order to actually do any debugging, you'll need to use a Chromium-based browser. You can use a normal install of Chrome, but because of some version incompatibilities in the debugging protocol, we recommend using [this specific version of Chromium](https://www.googleapis.com/download/storage/v1/b/chromium-browser-snapshots/o/Win%2F352221%2Fchrome-win32.zip?generation=1443839123039000&alt=media) ([mac version](https://www.googleapis.com/download/storage/v1/b/chromium-browser-snapshots/o/Mac%2F352221%2Fchrome-mac.zip?generation=1443838516381000&alt=media)) which matches the version of the browser running inside Tableau (just download and unzip).

## Debugging Using Chrome/Chromium
Once you have all the setup steps completed, simply go to [http://localhost:8696](http://localhost:8696) which will bring up the page selector UI. Pick the extension you want to debug from this page and debug just like normal.

![Remote Debugging](http://g.recordit.co/UsWdJEnOiR.gif)

### Debugging Loading / Initialization Issues
It can be difficult to hit breakpoints which occur during the loading of your page due to the remote debugging process. To help with this, we've included a menu option which causes your extension to load until you trigger it to.
* In the Debug Options dropdown menu, select Pause Before Loading
* Reload your extension
* In Chromium, go to the debugging homepage ([http://localhost:8696](http://localhost:8696)). Click the fist item listed (it will be completely blank but still visible) to attach to the browser instance.
* On the Sources tab, Find 'Event Listener Breakpoints' and enabled the 'Script' > 'Script First Statement' breakpoint.
* Back in Tableau, click the extension zone to load your page.
* The debugger will pause each time the first statement of a script runs allowing you to debug the startup process

![Startup Debugging](http://g.recordit.co/foucUWBiUJ.gif)

## Known Issues
#### Refreshed Page Fails
Unfortunately due to a bug with our embedded browser, refreshing a loaded page doesn't properly setup the communication between Tableau and the extension. This means that trigger a page reload will cause your extension to stop working. It's important to note that the 'Reload' menu option actually tears down and recreates the Browser control which means you'll need to establish a new debugging sessions whenever you click that.

