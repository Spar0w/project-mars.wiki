## Ethical Concern

As with most platforms developed for cyber research or emulation, we encounter the risk of our tools being used by malicious actors. It has been commonly seen that attackers will use tools at their disposal, regardless of the tool’s original intent. Additionally, if these tools work well, they will be associated with successful cyber attacks. Their use in active exploitation against an unwilling target is (mostly) at the behest of the tool’s original creators. Even something as simple as NMAP can end up being used by cyber criminals. The question thus is: is it ethical to build working exploitation tools knowing they may end up in the wrong hands?

## Mitigation 

As discussed in The Threat Emulation Problem, a main issue with threat emulation is making it too real. By adding commonly known IoCs, we can begin to mitigate this problem. By making it obvious that these plugins are simulations, the problem that Mudge brings up is mitigated.

Another issue that we have to mitigate is how we release it. If we do not release this the right way, it can fall into the hands of bad actors to be used maliciously. How we will release this is something we need to consider. Most likely, this is already mitigated as the plugins pretty much require the main platform. We could also just not release the plugins as well. 

## Sources

These sources discuss some issues regarding real life tools that have been used maliciously. Metasploit and Cobalt Strike were both originally written as threat emulation tools but have since been used by a number of malicious actors for malicious purposes. This is a main concern of ours when it comes to threat emulation. We do not want to create a tool that falls into the hands of bad actors like Metasploit or Cobalt Strike. 

Cyware. “Metasploit Framework: A Popular Tool among Cybercriminals: Cyware Hacker News.” Cyware Labs, Cyware, cyware.com/news/metasploit-framework-a-popular-tool-among-cybercriminals-7f22011d.

Mudge, Raphael. “The Threat Emulation Problem.” Cobalt Strike Research and Development, 3 May 2022, www.cobaltstrike.com/blog/the-threat-emulation-problem/. 