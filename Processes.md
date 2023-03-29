## Description
This plugin holds any and all functionality around managing processes. Contains functions to Start, Stop, and Get processes running on the target system.
## Available Functions
### StartProc
Arguments - 1
- Path of the process to start

### StopProc
Arguments - 1
- PID or Process Name to stop

### GetProc
Arguments - 1
- Process Name to get the information about

### GetAllProcs
Arguments - 0

## Playbook Syntax
```json
{"processes":["StartProc", "C:\\Users\\Public\\Documents\\firefox.exe"]},
{"processes": ["GetProc", "firefox"]}
```