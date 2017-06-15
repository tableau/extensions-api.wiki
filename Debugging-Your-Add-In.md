# Remote Debugging Javascript & HTML
Project Frelard embeds a webpage and runs a Chromium based browser inside of Tableau. Luckily, developers are able to debug this web browser using Chromium's remote debugging abilities.

## Setup In Tableau
* Inside Tableau desktop, drag out an Add-In onto a dashboard.
* Find the dropdown caret in the upper left or right corner of the add-in control
* After enabling debugging, click Reload to reinitialize the browser.

![Enable and reload](http://g.recordit.co/TcNTYA9566.gif)

Once you've done these steps, debugging will be enabled for all add-ins until it's turned off.

## Setup Chromium Browser
In order to actually do any debugging, you'll need to use a Chromium-based browser. You can use a normal install of Chrome, but because of some version incompatibilities in the debugging protocol, we recommend using [this specific version of Chromium](https://www.googleapis.com/download/storage/v1/b/chromium-browser-snapshots/o/Win%2F352221%2Fchrome-win32.zip?generation=1443839123039000&alt=media) which matches the version of the browser running inside Tableau (just download and unzip).

## Debugging Using Chrome/Chromium
Once you have all the setup steps completed, simply go to [http://localhost:8696](http://localhost:8696) which will bring up the page selector UI. Pick the add-in you want to debug from this page and debug just like normal.

![Remote Debugging](http://g.recordit.co/UsWdJEnOiR.gif)
