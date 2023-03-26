# Week 4
Week 4 was eventful. While working through the week Sam and I had to make an urgent and important decision to pivot back to Thin-DR (our platform designed as a backup in the event we could not work with Ali for whatever reason) or stick with Ali's platform. It came down to some of our personal frustrations with the development process. We knew entering this agreement we would not be able to see the code of the backend, but this ended up being detrimental for us. We would send data formed in what was believed to be the correct way, but it would fail to generate the correct response. This led to me being tasked with theory hunting based on objects. Do we have to stream X class over in X way? No? Then what? 

Ultimately, it came down to the final decision that we were being limited (Sam wanted plugins on a backend not frontend agent), so we had to discuss with Ali moving past the platform. Ali was very helpful and insightful. We agreed that since the primary architect of their platform would be unavailable for some time that it would be best to go our separate ways in this regard. I met with Ali to discuss these things and he was very interested in continuing to advise us on some of the threat emulation side like before. 

In terms of work done, I refamiliarized myself with Thin-DR. We made our change later in the week when I had less time to devote to the project. Next sprint I'm excited to hop back in.

# Week 5
Week 5 I got to hop into a part of the project I have been waiting to do for a while. Before the start of this semester, I had to work in C Sharp for another project that used plugins. I was developing a plugin for this system, and thus was exposed to its API and how it does things. I wanted to replicate a similar system into our platform. Specifically, I wanted to create a C# library that could be imported by plugins for our platform. This would enable plugins to share code from a central class library and interface directly with our platform. This library became a separately shippable DLL that now any developer could use to make a plugin.

Essentially, this library is a declaration of a `Plugin` class with various methods. This enables uniform plugin programming and establishes their instances as objects within Mars. I also recoded the loader responsible for handling plugins. Now the client can instantiate a `Plugin` object with that assembly built into it. This enables caching of plugins while also enabling us to better interact with the compiled plugin. This lays the ground work for us to begin constructing the pieces of the platform.

# Week 6
I spent this week working on continuing to establish a good plugin API core. Sam had temporarily coded a system for plugins to handle inputs through providing the server a json options file. I instead coded a system where plugin commands and their arguments are defined inside the plugin code itself using C# attributes. Spent a lot of time into testing that and getting it just right. Had to bug fix a lot of issues that resulted cause of this change in the server code. Server is now able to load plugins in its memory too to analyze the commands to present to the user. 

# Week 7
Week 7 was about closing up the sprint. I fixed various small bugs that had arisen with the platform code I introduced last week. I began preparing for a system in which plugins can exist on specific versions of their API. The plan is to provide cross version compatibility when different plugin apis are developed. This is because I plan on making certain future changes to core features, and would like to avoid recompiling/recoding everything frequently.

# Week 8


# Week 9
This week involved looking back at existing code and working to refactor/clean it. I spent time researching ideas on how to better implement Plugin command method arguments. Likewise, I started writing documentation on how to actually build a plugin now. A key problem I discovered is that plugins will crash if they depend on a library that is not already imported by the main agent and server. I reckon next week I will get to fixing this by using a process of iterating over plugin dependencies and mounting them during runtime too. 