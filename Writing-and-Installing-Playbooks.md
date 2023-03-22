## What is a playbook?

A playbook for Project Mars is a JSON file instructing the server to queue up instructions quickly in a client's Command Queue. This Command Queue is the same one that is used when running a plugin or command from the server manually. 

We went with JSON as our playbook language simply because C# does not have native YAML support which would have been our preferred markup language to use. 

## Playbook Syntax

Here is a brief example of a playbook that covers all the current features of a playbook and its syntax:
```json
{
    "playbook":{
        "plugin":{
            "chromeopener":["OpenChrome"]
        },
        "command":{
            "powershell -c \"whoami\"":"null"
        },
        "pluginArray":[
                {"fetchlogs":"null"},
                {"chromeopener":["OpenChrome"]}
        ],
        "commandArray":[
            {"powershell -c \"ping -n 1 google.com\"": "null"}
        ]
    }
}
```

As you can see in the example, playbooks offer the ability to run single plugins, single command line commands, multiple plugins, or multiple commands. A `plugin` JSON key tells the server to queue up a single plugin with the details provided while a `pluginArray` key tells the server to load multiple plugins into a list to send to the client. The same is true for the `command` and the `commandArray` keys. The client will end up executing each of these instructions in the order provided by the playbook. 

When telling the server about a plugin you want to load, you need to provide the name of the method to run as well as any input needed to run said method successfully. Take this as an example:

```json
{"processes":["StartProc", "C:\\Users\\Public\\Documents\\firefox.exe"]}
```

This will run a plugin called `processes` with the method of `StartProc` and the input of the executable. The name of the method will always be first in the argument array. After, you can provide as many inputs to said method as you need. Here is another example:

```json
 {"dropper":["Drop", "C:\\Users\\Public\\Documents\\firefox.exe", "URL"]}
```

This will run a plugin called `dropper`, with the method of `Drop` and the inputs of the path and the URL. 

## Installing a Playbook

Installing a playbook is just like installing a plugin. You need to place a playbook in your server's playbook directory. This can be found here:

`project-mars\server\data\listeners\LISTENER\playbooks`

When a new playbook is placed in here, the server will need to be restarted for it to be loaded in the menu and be ready to be run. 