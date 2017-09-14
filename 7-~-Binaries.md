Rogue
-----
You will need a compiled version of Rogue.
We suggest you use the one updated by [AntHive](http://www.anthive.com/project/rogue/), which is the one we used.

Rogomatic
---------

If you want to use Stalkomatic to build an history for supervised learning
you will need Rogomatic binaries.  
Rogomatic source is avaible on the internet but the original code doesn't work
well on modern machines.  
Luckily [AntHive](http://www.anthive.com/project/rogue/) released an updated
version of Rogomatic, with lots of bugfixes.

Even so, this project needed further fixes, namely:
* Support for x64 machines (avoid crashes)
* Make the player move only one step at a time

Our version of Rogomatic, based on AntHive works, can be found [Here](https://www.github.com/rogueinabox/rogomatic).  
Rogomatic still freezes occasionally ( we don't know why :/ ) but Stalkomatic has workarounds
built in to avoid crashing.
