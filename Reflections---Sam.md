## Week 02

This week, Damir and I started drilling down on what we needed to get started for this sprint and for the capstone as a whole. We started by readdressing where we were at and what we might want to change. We decided to shift our focus towards a more modular approach to threat emulation rather than just emulating a very specific piece of malware or attack as a whole. Instead, we want to build the smaller parts as separate pieces that can eventually be configured to emulate any threat. 

With this shift, we met with Ali and with Joe to discuss this change and shift in focus. To start, we decided we needed a foundation for what we are to write for the rest of the semester -- so we began to write a [REDACTED]. [REDACTED] was started this week. I personally began to set up how our code would be organized and how the [REDACTED] core would work. This was not finished but started. 

An issue that came up with this whole process was understanding what the code that was written before us was doing. [REDACTED]. This presented a challenge that was slightly addressed by setting up [REDACTED] on the [REDACTED]. This strengthened our understanding of how the software we are dealing with works but also provided a learning opportunity for understanding already written software without the source code itself. 

To continue this coming week, we'll be continuing to write [REDACTED] with the knowledge and direction that we gained this past week. We plan on getting this agent completed end of week. 

## Week 03
This week we buckled down and got to work on writing our [REDACTED]. I started working on the [REDACTED], writing classes for all things [REDACTED]. This posed a challenge as the [REDACTED] code example we were provided was really hard to read and decipher and make sense of. I was able to get the [REDACTED] to respond to the custom [REDACTED], but not exactly in the way that we wanted it to. This was frustrating as I was pretty sure that I provided the [REDACTED] everything that it wanted in order to [REDACTED]. Despite this set back, I believe that we are on track to finishing it up this week. With Damir working on other aspects of the [REDACTED] and me working on the [REDACTED], I think we'll make it by the end of the sprint. 

Something silly I ran into was that the [REDACTED], I realized too late, was using a [REDACTED]. This, I originally thought, was unnecessary, but it seems to be. I was initially just doing [REDACTED], but that was not the right way of doing it. 

## Week 04

This week marked a crucial steppingstone in our capstone development. We made the decision to pivot back to our own backup platform as our main one rather than sticking with Ali's. This decision happened as we simply couldn't figure out exactly what was going on with the other platform, and it was drastically hindering our ability to make progress in our capstone. So, with the decision made, we began to make steps to move away from the old platform, with Ali being helpful in this process. Damir worked on the relations between us and Ali while I started to rebrand **Thin-DR** (our backup platform) into **Project Mars** (our now main platform). With this included the playbook system that is crucial to our plan of developing small plugins that can work together in a number of ways. This got me excited in the capstone again as I knew exactly how to do what I wanted as all the code was ours. 

Overall, while stressful, this week and sprint was productive and important for the future of this project. I am excited seeing the playbook system work pretty intuitively and I think we'll be able to do some pretty cool stuff from here on out. 

## Week 05
This week was very productive. I decided to begin this sprint by writing a dropper plugin for the platform. Writing the plugin itself was not a problem, but I realized that there was not really a clean way to provide multiple inputs to any plugin (which the dropper needed). I spent most of my time rewriting how the UI, plugin backend, and playbook system worked purely so that users could add input to plugins. This proved more difficult than I thought, purely because the data structures that needed to be made and tossed around are a little complex. The main structure that was being tossed around was a just a string array. This was fine when we only had one optional input, but now that some plugins needed more than one input, I needed to make it a `dynamic` array. Fun fact, `dynamic` typed objects in C# are actually just JSON to the compiler. 

I completed the backend support for this functionality, but now I needed a good way for the user to provide this input. For this, I changed how plugins work just a little bit. Plugins now need a JSON configuration file installed in the listener alongside the compiled DLL. This is so that the server can easily read information about the plugin such as its name and amount of parameters it needs to take. This allowed the menu to dynamically ask the user for parameters to input rather than have anything be hardcoded. 

This was all work that needed to be done for the platform, and now it's implemented. The dropper plugin works and sets a good precedent for the rest of the plugins that need to be written. 

## Week 06
This week I did a lot. I wrote some basic plugins to handle and manage processes on the client. This led to fundamental problems within both the server and the client code which were fixed along the way. I changed somethings with how plugins worked such as inputs and how the server loads those in the first place. I added optional UI sections to match. I also added some saftey to the UserInput so that if no clients, plugins, or playbooks are installed, then options for such will not appear in the User Menu. I also cleaned up the User Menu code so that it is more readable/manageable. When this was all said and done, I realized that playbooks didnt want to work, but I narrowed down that bug to dynamic (ew) types and JSON parsing problems. I fixed those issues as well. After, I developed a new simple playbook to show off those new plugins as well as all the new stuff I added.

After all this development, I ran some tests. First on Linux where it didn't work (surprise), and then I tested on a small but larger scale with 3 clients. This worked flawlessly. I would call it a successful week for me.

## Week 07
This week was spent mostly fixing bugs and cleaning up some code. With Damir's new method of reading plugin information for the server, I conjoined the processes plugin into a single plugin as well as porting the old plugins over to this new method of defining the information that we needed. With this, new UI needed to be written to provide a good way of selecting which specific method the user wanted to run and if any input to said method would be provided. This was written as well as changing the playbooks to be able to use specific methods of a plugin. I also started developing a registry plugin, but I didn't finish it as I don't know what direction we want to take that plugin.

Overall it was a relatively productive week, but I feel like we could have written more plugins. Though, I think the path we are going is a good one as the more plugins we develop, the more we realize flaws in the base platform, allowing us to strengthen our base. I think with this strong base, we can now really shift our focus into emulating threats. If we shift our focus to doing the actual threat emulation, I believe we can really come up with the plugins we need and then develop a playbook to use those plugins. Next sprint I think we will start this. 

## Week 08

## Week 09
This week was spent cleaning up what we already had as well as preparing for an "official release". Basically, we just wanted everything to look nice before we made the repo public. I spent a lot of time reading code to see what needed to be refactored. I then wrote a lot of documentation on how to use and set up Project Mars. At this point, most all the documentation has been written, I just want to add instructions and information for each of the individual plugins that we have. There are also some bits of code that I just didn't refactor/clean up before the release was created, so I want to also clean that up this coming week. 

## Week 10
This week was spent writing some more documentation and cleaning up we had a little bit more as well as thinking about next sprint and what we should do to wrap things up. 