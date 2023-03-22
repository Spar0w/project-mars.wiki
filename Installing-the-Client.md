# .NET

Installing the client will require .NET 6.X to be installed on the endpoint. This can be downloaded and installed from Microsoft here: https://dotnet.microsoft.com/en-us/download/dotnet/6.0. 6.X is the one Project Mars was developed under and will be needed to run the binary provided in the release, however you can theoretically compile and run the server under .NET 7.X. After the install, restart your shell session if you are running one at the time of install.

# Client First Run
In order to run the client, you will need to have your [server installed](https://github.com/Spar0w/project-mars/wiki/Installing-the-Server) and configured first. Without this, the client will simply not launch. Once it is able to contact the server, it will run without stopping even if the server goes down for any reason.

To run the client, run the following command:

`.\client.exe SERVERIP SERVERPORT` 

