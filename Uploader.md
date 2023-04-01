## Description
This plugin handles the process of uploading a file from the client to the server.

Make note that the actual functionality of sending files is baked into the client: `[Task SendFileToServer](https://github.com/Spar0w/project-mars/blob/9fdc629276fcc5fd2bb89714d9a2f33b2cc3452d/project-mars/client/Client.cs#L116-L138)`
## Available Functions
### SendFileToServer
Arguments - 1
- Path of the file to send to server. Relative to client process or absolute.

## Playbook Syntax
```json
{"uploader":["SendFileToServer", "C:\\Users\\Public\\Documents\\firefox.exe"]}
```