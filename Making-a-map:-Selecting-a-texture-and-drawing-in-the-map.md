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