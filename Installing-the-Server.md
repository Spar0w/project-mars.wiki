## .NET

First of all, you are going to want to install .NET. All you need installed is the SDK which can be found here: https://dotnet.microsoft.com/en-us/download/dotnet/6.0. 6.X is the one Project Mars was developed under and will be needed to run the binary provided in the release, however you can theoretically compile and run the server under .NET 7.X. After the install, restart your shell session if you are running one at the time of install. 

## Server First Run

Download the release or the source provided in this repo. From the command line (preferably PowerShell), run the server like the following:

`.\server.exe LISTNERNAME 127.0.0.1 9001`

This may error on the first run, complaining about a log file. At the current time of release, this is a known bug. All you need to do is run the server again and the error will be solved. 

This command will start the server and, if it's the first time running the server with that listener name, will create all the directories and other files needed to run the server correctly. 

![](https://github.com/Spar0w/project-mars/blob/main/wiki/serverfirstrun.png)

The server menu is stripped down on first launch until clients, plugins, or playbooks are setup. The menu will expand as more options become available to it. This is a mitigation in hopes of preventing the user from running commands/plugins that don't exist. 

It's possible that you believe to have set up a listener with clients and plugins but still see the menu options above. In this case, double check that you are running the server with the correct listener name that you set it up with. 

Further Reading:
- [Installing the Client](https://github.com/Spar0w/project-mars/wiki/Installing-the-Client)
- [Installing Plugins](https://github.com/Spar0w/project-mars/wiki/Installing-Plugins)

