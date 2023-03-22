![](https://github.com/Spar0w/project-mars/blob/main/wiki/pluginloading.png)

## Overview

When you have a server set up and configured, you will need to install plugins to the server if you want to use the plugin system. There are a few ways to achieve this, but essentially all you need to do is drop a compiled plugin DLL into the server's plugins folder.

Plugin Path: 

`$SERVER_ROOT\data\listeners\LISTENER\plugins`

When a plugin is placed in this directory, the server will need to be restarted in order to properly install it to the server. This is necessary as the server partially loads the plugin on startup. 

## Script

Provided in this repo is the [Compile and Test](https://github.com/Spar0w/project-mars/blob/main/project-mars/plugins/compiletestplugin.ps1) script that will attempt to compile the plugin as well as move the plugin DLL into the specified server's plugin directory. An example run of this is below:

`.\compiletestplugin.ps1 listener`

Running this script while in a plugin's directory will attempt to compile the plugin as well as install it in the server named `listener`'s plugin directory. This script is very useful when developing you own plugins. 

Further Reading:
- [Writing and Installing Playbooks](https://github.com/Spar0w/project-mars/wiki/Writing-and-Installing-Playbooks)