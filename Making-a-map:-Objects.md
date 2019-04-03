Objects are by far the most complex part of TeddyBear to understand. They can due to that even be quite a chore to set up, and yes, not doing this properly can even lead to neat bugs. However, proper use of objects can really enhance your map greatly. They are even essential to proper usage of TeddyBear.

## What do they do?

A short answer cannot be given, but I shall name a few examples:
- In Cynthia Johnson an object is used in each map to determine Cynthia's starting position. This object also contains the data about which direction she must be facing when the puzzle starts.
- Also in Cynthia Johnson the object system was used to put in Cynthia's enemies, as well as keys, locks, pushable blocks, weapons, well except for walls, floors and decoration, everything. And yes, the points witches should teleport you too, as well ;)
- In Dyrt maps have multiple starting points depending if the player walks in from the world map, or going through doors, stairs, whatever... All objects. 

Well given all that, I guess the importance of objects is clear.

## A basic overview of how TeddyBear handles objects.

For objects a very special kind of layer is introduced. This layer is very special as it's the only layer that can hold multiple things on one position. So yeah, you can basically pile up tons of objects on one spot, although you can wonder if that is wise thing to do, but possible sure, as long as your RAM can take it :P
In most cases you only need one object per spot, but I did support this pile-up getup for many reasons that would be very much text to put in this part. Each object can contain several variables which contain data on their own.

This complexity is also the reason why the wizard doesn't handle these, despite them being so important. 

## Before you can use objects in TeddyBear, we need to configure them first.

And for that you'll need to break open the project file itself. Yup. It's in your project folder, and has the same name as your project suffixed with ".Project.GINI". It's a Unix based text file, any text editor compatible with the Unix format (so don't use Notepad) can open it. I prefer Geany myself, but I guess Atom, SublimeText and even (yikes) VIM should be able to do it.

GINI is very simplistic in syntax. It can basically hold two kinds of data. Variables and lists. All lists are headed with [List:ListName] and the variable block is headed with [vars], and the vars just come in VAR=VALUE basis. Names of lists and variables are case INSENSITIVE, so "NAME", "Name", "name" or "NaMe" are all the same variable in GINI. Well, easy as pie. So far the easy part. :P

==UNFINISHED DOCUMENT==