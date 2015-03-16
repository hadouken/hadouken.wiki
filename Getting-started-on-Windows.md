# Getting started on Windows

Getting started with Hadouken on Windows is easy. Just download the latest MSI package from [our build server](https://builds.nullreferenceexception.se/viewType.html?buildTypeId=hadouken_core_ContinuousWindows&guest=1) and install it on your designated Hadouken server.

## Installing Hadouken

After you've downloaded the installer, run it. Here's what you'll be going through.

### License notice

It is not a EULA, however it is a license. More specifically, the MIT license.

![License notice](http://i.imgur.com/IM9wONC.png)

### General configuration

Since Hadouken is running headless, here is where you'll be specifying the general settings. You can change these later by editing the file `C:\ProgramData\Hadouken\config.json`.

![General configuration](http://i.imgur.com/XsHIJFk.png)

### Feature selection

There's not a whole lot to see here. The default features are recommended.

![Feature selection](http://i.imgur.com/H4LBKwa.png)

Click "Install" to begin installation.

### Finishing up

When the installation completes and you're finishing up, you can optionally check the only box and have the installer automatically open a browser for you pointed at [remote.hdkn.net](http://remote.hdkn.net/#/configure).

![Finishing up](http://i.imgur.com/MeE4UKO.png)

## Remote access

After the installation is finished, you head on over to [remote.hdkn.net](http://remote.hdkn.net/#/configure) and configure the remote client. Configuration is easy. Here's mine,

![](http://i.imgur.com/Vd5Cy9G.png)

As you can see, I installed Hadouken on a separate computer. The remote client will be able to resolve the IP correctly since Hadouken runs with CORS enabled and all requests are made directly from the browser to your Hadouken instance. You can optionally press "Test" to test the connection - it will tell you what it finds.

### The torrents view

The torrents view gives you an overview of the torrents you have running in Hadouken. It also features a fancy network speed graph. I have three torrents running.

![](http://i.imgur.com/Rp2Mpam.png)