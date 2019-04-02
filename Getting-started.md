TeddyBear is a tile based editor, which is not that hard to understand, but it does require a few things to be taken properly in order. When you are completely new to TeddyBear the quickest way to get started is by running TeddyBear.exe
This is not the editor itself, but only a quick launcher connecting to a quick project creation wizard and the editor itself.

![image](https://user-images.githubusercontent.com/11202073/55401788-13d64700-5552-11e9-92b2-5b8adce91870.png)

Before you do anything in TeddyBear the "Workspace" folder must be set. This will be the folder where TeddyBear will store all the maps and configuration. If you main hard drive is an SSD, I strongly recommend to put in a secondairy hard drive that still works with the old fashioned magnetic system, either internally or by USB. Software development is a very good way to kill an SSD based device quickly. You can refer either on the classical way "D:\MyMaps", but as you can see above with the "scyndi:" prefix, volume labels can be used this way (see AltDrive section for detailed info). TeddyBear will see / and \ as the same character and use both for folder separation, regardless of being on Unix or Windows (although TeddyBear was not fully set up for Unix). 

TeddyBear works in projects. Projects contain the data about where the maps are stored (could be in the TeddyBear's project system, but also (very handy if you have a JCR6 merging system) in the project folder of your own project), and several configuration data. As projects can take awhile to figure out I've included the creation wizard. By selecting "**NEW PROJECT**" and clicking "Create project" the wizard will start up.

![image](https://user-images.githubusercontent.com/11202073/55402238-43398380-5553-11e9-8c4b-89a500fecab1.png)

Well, the wizard contains the very minimum data every TeddyBear project should at least contain. Title of your project speaks for itself I suppose. The "Meta Data" is nothing more but a set of strings set to every Map in which you can define several things and your game should get these loaded. Name of the level, the name of the background music file, those where the kinds of things I had in mind when setting this up. TeddyBear itself doesn't need this data at all, it will just allow you to edit and save it. Your game can benefit from setting that stuff right.

"Location map files", allows you to save the map files where you want. When you are new to TeddyBear, I recommend to leave it to "*InProject*". "Texture Folder" is a bit in the same league but then for the textures to be loaded.

# Layers

Now this is where it becomes more complex and more important. Setting this right will be very deciding in how your program will function. TeddyBear can use any number of Layers (based on how much RAM you can spare for this), to draw a map. My Cynthia Johnson game (which was written with TeddyBear) uses three layers. Floors, Walls and Decoration, and since these are the standard lay sets usable for... well... any game... I've used those three names, but you can decide otherwise. Also think well about the order, as the TeddyBear editor will use the same order, making the first layer you mention more on the background and the last one you name on the foreground. In your own game you can do this differently if you like, but for the TeddyBear edit that is the way it goes. Layers prefixed with "Zone_" will function as a zone, see the "working with zones" section for more proper information on that.

The only thing not covered in the wizard is objects. This is because they are not possible to capture well in a wizard, as they are the more complex part of a TeddyBear map.

# Done

When you create your project, the wizard will try to create several folders and create the project main configuration file. In your workspace folder will then be a folder with the name you just gave it, and in that folder will now be a file called "<yourprojectname>.Project.GINI"
GINI (GINI Is Not Ini) is a very simplistic configuration format which is just saved in text format, so you can edit it in your favorite text editor (although I recommend against notepad, since GINI files are preferably saved in Unix format which Notepad hates) you can modify all settings afterward, and especially once you want to set things up for working with objects, you will need this 😆 

If you put "*InProject*" on both Maps and Texture Folder there will also be a "Maps" and a "Textures" folder here. You can place all tile texture files (preferably in .png format) in the Textures folder then, and "Maps" is where the maps will be stored. When you've used the editor itself already there will very likely be a folder named "MapSettings" and well, what you can find is is what the name implies. Configuration of each map (which is only used by the Editor, so your game should never need it). Those configuration files are also in GINI format. 