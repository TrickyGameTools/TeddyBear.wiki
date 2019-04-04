Here I'll explain how a TeddyBear map is saved.

This is only important if you don't want to use my C# classes and want to set up your own TeddyBear reader/handler.

First of all, TeddyBear maps are in their native form nothing more but JCR6 files.
This is what the JCR6 cli tools dumped out when I listed out the test level I created:
~~~
JCR6 - Command Line Tools!
Coded by: Jeroen P. Broks
(c) Jeroen P. Broks 2016-2017

JCR6 installed in   C:/Users/Dhr. Broks/mybin
JCR6 now running in windows

Reading: E:\Projects\Maps\TeddyBear\Test\Maps\Test Map

MainCode  Type                  Entries  Main File
========  ====================  =======  =========
Test Map  JCR6                        7  E:\Projects\Maps\TeddyBear\Test\Maps\Test Map
        This resource has 1 main file

Storage Used
======= ====
Store      1
lzma       6
        2 storage/compression algorithms were used in this resource

 Real Size Comp. Size Ratio   Offset MainCode    Storage Entry
========== ========== ===== ======== ======== ========== =====
         1          1  100%      53D Test Map      Store Data
      1749        429   25%       33 Test Map       lzma Defs
     10216         70    1%      1E0 Test Map       lzma Layer_Deco
     10216        123    1%      226 Test Map       lzma Layer_Floors
     10216         94    1%      2A1 Test Map       lzma Layer_Walls
      1038        429   41%      390 Test Map       lzma Objects
     10216        145    1%      2FF Test Map       lzma Zone_TestingZones
        This resource has 7 entries
~~~
Well, yeah, as you can see, it's just a packed file with separate files inside them. By default packed with lzma, although other compression methods are possible.

# What do these files contain?

- Data
   - Just the meta data that you can set when pressing ctrl-M inside the editor (I didn't set it in this map, so that's why it's only 1 byte long in the shot above. Normally it's a bit bigger). ;)
- Defs
   - Definitions, such as grid, layer sizes and that kind of stuff.
- Layer_ prefixed files
   - As the prefix implies, these files exist per layer
- Objects
   - Contains all the objects data
- Zone_ prefixed files
   - Yup, the zones.

A few things are important to note:
- JCR6 is case insensitive with the file names inside the JCR6 file (yes when running on Linux).
- JCR6 supports merging JCR6 files, and thus you can put multiple maps inside one JCR6 file. The editor doesn't support it, but the TeddyBear Classes have been setup to support it. Each map will require its own folder then. 
- JCR6 does not support folders in the way 7z, rar and zip do, but you can 'fake' folders by just going this way "MyDir/MyDir2/MyFile.txt". JCR6 uses only the normal slash for directory separation (even on Windows and DOS), and most JCR6 systems I set up will automatically correct it if you try to use the backslash, but you can never fully count on that, and then you'll get funny results. Slashes only.

# Now how to read out each entry?

Now it goes without saying that before you start reading an entry you should decompress it first, and when you got the decompressed data, you can start reading it. All entries are in a binary format, but not in a regular way as byte 1 is this and byte 2 is that. The formats are tag based to make them flexible and able to handle future features, without losing backward compatibility with maps made in older versions. 
Most files use a byte as a tag to tell TeddyBear what kind of data to expect. Byte 1 can lead to data a, and byte 2 to data b, etc. Ints are all 32 bit integers. Strings are mostly saved prefixed by an int containing the string's length and then the string itself. Strings only support classic ASCII or UTF-8 if you like or 8bit characters or whachammacallit. Non-ASCII characters are not supported, and most TeddyBear readers can be expected to either crash or otherwise show very undesirable behavior if you try to put that kind of stuff in.

## Data

Well this is the simplest file of all. 
- One string containing the name of the string variable
- One string containing its value
And this over and over until the end of the file has been reached.

## Defs

Defs file are separated in mini segments. Each segment starts with a byte that functions as a tag, telling Teddy Bear what will come next.

- Tag #0: Grid
  - Int GridX
  - Int GridY
- Tag #1: Tex-Resize
  - Boolean TexResize
    - This feature was never implemented, so basically this should always be 0.
- Tag #2: Map Size
   - Int Width
   - Int Height
     - Note: If width is 100, then the width goes from 0 to 100. 
- Tag #3: Textures
   - Byte TextureNumber
   - String TextureFile
- Tag #4: Layers
   - String LayerName
     - Note: This tag can be repeated for each layer. So if there are 6 layers, than this 6 can be found 6 times.
- Tag #5: Zone Name
     - Byte Index
     - String Zone Name
       - Note: This tag can only be used when the last tag #4 refered to a zone. If tag #4 was never called at all or if tag #4 didn't refer to a zone, bad stuff can happen.

# Layer & Zones

There is first a head segment where tag based sub-segments are called for extra data. At the end when tag 255 is found the tiles are just dumped out in bytes.

- Tag #0:
  - Boolean MultiByte
    - This was meant to make TeddyBear support 32 bit maps in the future allowing more than 255 textures. The feature was never implemented and definitely not planned for the short term, either!
- Tag #1:
  - Int Width
  - Int Height
    - Note: These should always be the same as in the Defs file. Although coming up with other values is possible, but the editor wasn't set up for that, and it's considered bad practise too!
- Tag #2: HotSpot
   - Char[2] HotSpot
     - Note these are just 2-char strings (without length header as it's not needed). By default these should be BC (Bottom Center). There is also TL (top left), TC (top center), TR (top right), CL (center left), CC (center), CR (center right), BL (Bottom left) and BR (Bottom Right). Unless you really know what you are doing you should just ignore the fact that other settings than BC are possible!
- Tag #255: End of header data, let's load the map!
  - Just a dump out of all the bytes needed to form the map. Please note this works per collumn and not per row. An oversight in the first code to make this work, and never 'fixed' as that would only cause compatibility issues.

## Object file

Very important here is that the same tag can come in multiple times, and the object files uses that possibility like crazy. 

- Tag #0: New Object
  - Whenever this tag comes a new object is created, and all other tags will refer to this object until tag 0 appears in the object file again! X and Y will determine the position on the map.
    - Int X
    - Int Y
- Tag #1: Object Data
  - Will assign the object data to the object.
    - String key
    - String value
- Tag #2: Object Type
  - Will tell TeddyBear what kind of object this actually is.
    - String ObjectType

Now TeddyBear is by default set up to always autocreate a data field named "TeddyID" and to assign a kind of unique key to this. The way this is generated can differ per Editor version. If not present in the file TeddyBear can even generate this. TeddyIDs are merely meant to give all objects a unique identification code. It's best not to modify this.

And that should cover it all. 