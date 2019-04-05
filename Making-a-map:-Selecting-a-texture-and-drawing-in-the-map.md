# General approach

A Teddybear map can bear 255 textures in the current version. A few measures to expand that in the future have been taken, but I actually doubt you'll even need that unless you are very extremely beyond professional. 

(Yes, nerds out there, it's 255 and NOT 256, as value 0 is reserved for containing nothing at all).

Now before you start drawing the first thing you do is assign a texture to a texture slot. You can select any of the slots (please note TeddyBear numbers them with the hexadecimal system, so after 0-9, the letters A-F will follow). You can get the full texture list your project has access to with ctrl-t. This is of course decided by the folders you've set up in your project file. If you just used the wizard and set the Texture Folder to "*InProject*" they'll need to be located in the "Textures" folder of your project folder. In learning curves and testing stuff that'll do fine. In actual game projects things might need to be different. Just click any texture you want (or escape to cancel).

Now if you try to "draw" with your textures, you'll notice an error will pop up saying the allowance has not been set. Now the "allowance" system (I hate the name, it was just the first that popped in mind and it remained ever since), will allow you to use textures on some layers. I put in this system because I've had TONS of work because of modifying wrong layers and since a human can't see the difference, but your game will, bugs are inevitable that way. This system is therefore set up to "protect" you. Press ctrl-o to open the allowance screen.

You will see four settings for each layer.
- *Deny* This will just block a texture from being used on that layer (and throw an error even. Don't worry, it won't crash the editor). 
- *Allow* This will just allow the texture to be used on this layer without any objections.
- *Annoy* This will allow the texture to be used on this layer, but some annoying notifications can pop up somehow. (In some early versions of TeddyBear for C# this feature may not work).
- *Auto* This will basically override all other settings, and whenever you draw with this texture, TeddyBear will automatically switch to the layer set. (Please note that if you set multiple layers on Auto on one texture that you are actually doing something stupid and the results can be a bit surprising, so never do that).

And now you can just draw textures in with the "drag-squares" method. 

# The "All Textures" feature

Isn't it sometimes a bit frustrating? Having to lead each and every texture one by onto each spot? Yes, it is, and it's not needed, either! Why would you do such stupid work yourself when you can let the computer do it, eh?

When you call for the "All Textures" feature, either in the pull down menus or by pressing ctrl-r, TeddyBear will ask you for a "prefix". Now TeddyBear will try to assign all textures with that prefix it can find to the first empty spot it sees. Of course, once all spots have been taken, no more textures can be loaded, and TeddyBear won't even attempt to.

Now what good does this do, you wonder? Imagine this. You are creating a platformer with TeddyBear and you've decided to give all world its own theme. For example, first a circus theme, and then a horror theme and so on. If you create, say 5 maps per world, it would be very very frustrating having to lead all circus textures for all maps in this world, right. Well, if you now type "GFX/Textures/Circus/" for example, all textures in this folder will be loaded. The order is mostly alphabetic. Also note this system is (YES, EVEN ON LINUX) case INsensitive. (Nerdy talk: This is because TeddyBear fakes a JCR6 file out of your texture folder. It pretends to be a JCR6 file, and since JCR6 handles its entries case insensitively, it will do the same with your folder). 