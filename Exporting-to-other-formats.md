At the moment this document was written TeddyBear maps could be exported to Lua, JSON, Python and JavaScript.

Of course, JavaScript and JSON are officially the same thing... Well, almost. When exporting to JSON you get a pure JSON file, while when exporting to JavaScript a .js file will be created containing a variable holding the map, and that's well, that's it. Python and Lua are both exported in "module" form to be called with "import" and "require" respectively.

# Exporting with the cli tool

At this time you need the file "TeddyXport.exe", which is a cli tool, to do the job. It will need the same main config as all other utilities to function as it will need to know where your projects and such are stored. And basically it works like this:

~~~batch
TeddyXport -Project MyGameProject -To E:\MyGameProject\MapsInJSON -Target json
~~~
And it will export all map files into json and store them in the map set with the "-To" flag.

# A few advanced features

Since the cli tool needs to read your project file (it needs to know where your maps are stored after all), you can automate things a little.

For example if you add these lines to the project files in the [var] tab:
~~~ini
XPORT.TO=E:\MyGameProject\MapsInJSON
XPORT.TARGET=json
~~~
And if you then do this:
~~~shell
TeddyXport -Project MyGameProject
~~~
The exporter will know what to do next and then you can leave out "-To" and "-Target" since your project file provides those flags for you. You can still set them in your command line and then they will override your project file settings. Handy for temporarily debug sessions in which you don't want to damage your main project.

# Why so complicated? Can't I just let the editor itself do the work?

Certainly. Any version later than 19.4.6 should provide this service for you. Just add the next lines to your project file:
~~~ini
XPORT.TO=E:\MyGameProject\MapsInJSON
XPORT.TARGET=json
XPORT.EDITAUTO=yes
~~~
Of course you may need to set 'json' and the path differently in accordance to your liking, but hey, this is already a nice way to go. Now TeddyBear is not able to read JSON or Lua, so when you save the map is still being saved in its native TeddyBear format, but along with it the export of the map you are editing will then take place immediately. 

Please note, if XPORT.TO and EXPORT.TARGET are not set, then exporting will not happen!

# Auto-export vs using the cli tool

There are many reasons why one should either use one, or the other option. What option is better solely lies in your perspective.

### Why the cli tool:

- If you work in a team and the level designer works separately, the exported files can be useless to them. Not setting the editor to do things automatically can then speed things up as save times can be shorter, especially on large and complex maps, especially when tons of objects are used. If the coders can then at a later time use the cli time to keep the exported levels in sync you may have won half the battle.
- If maps look faulty and are in need of a lot of twiching and tweaking and whatever, you may not want to export them right away, but do this later, as otherwise all faulty data may end up immediately in your game project. With the cli tool you can first make sure you got everything in the editor right, and do the giant export then.
- The CLI is the only part of TeddyBear of which I am very sure it will work on Mac and Linux (providing Mono is installed) 😝 

### Why use the auto-export:

- Takes effort away. Using the cli separately is an extra action, you may not want to do all the time.
- If you don't know how to use a cli, then perhaps that's not the way you wanna go.

# A few last notes:

- Both the cli as the auto-exporter in the editor will create your export folder automatically if it doesn't yet exist!
- When the auto-exporter is enabled, the editor will always first save the map in its native format and perform the export after that. So if any errors pop up or the editor even crashes upon exporting, you can at least rest assured you didn't lose any data. Backing up regularly is still recommended though.

