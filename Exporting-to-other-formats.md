At the moment this document was written TeddyBear maps could be exported to Lua, JSON, Python and JavaScript.

Of course, JavaScript and JSON are officially the same thing... Well, almost. When exporting to JSON you get a pure JSON file, while when exporting to JavaScript a .js file will be created containing a variable holding the map, and that's well, that's it. Python and Lua are both exported in "module" form to be called with "import" and "require" respectively.

# Exporting with the cli tool

At this time you need the file "TeddyXport.exe", which is a cli tool, to do the job. It will need the same main config as all other utilities to function as it will need to know where your projects and such are stored. And basically it works like this:

~~~batch
TeddyXport -Project MyGameProject -To E:\MyGameProject\MapsInJSON -Target json
~~~
And it will export all map files into json and store them in the map set with the "-To" flag.