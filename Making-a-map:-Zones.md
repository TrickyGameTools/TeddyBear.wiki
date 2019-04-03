Every layer of which the name has been prefixed with "Zone_" will be seen as a zone.

# What is a zone?

Zones are just map layers just like normal layers, but where normal layers have textures tied to each tiles, zones are simply invisible. 

# What is their use if they are invisible?

That is dependent on your needs as a game programmer. And I shall give you a few examples of ways in which zones have been used.
- In Wolfenstein 3D (and the games using the same engine such as Blake Stone), zones play a very vital role. Never noticed how some enemies can hear you when you shoot, but only if you are in the same room with them (or when the door between your room and that of the enemy is open)? How did they do that? Zones. Although these games are made with TEd (The name of that editor was the inspiration for the name TeddyBear), which is far less sophisticated than TeddyBear (most of all because TeddyBear could take advantage of an object oriented environment and lesser hardware limitations than TEd had to deal with), the zones and walls are on the same layer, but the effect is the same. When you are in zone #1, the enemies on zone #2 won't hear you, and vice versa. The doors are used to connect the two zones, so when the door between zone #1 and zone #2 is open, the system knows that the enemies in zone #1 and zone #2 should hear you when you shoot, but as long as the door to zone #3 is closed the enemies there won't hear you. I've created some maps for Wolfenstein 3D myself, and this brought me to the idea to put in a very sophisticated zone system. It has been used in my experimental "Realms of Ryromia" project, (which I had to cancel... Unfortunately), to create a similar effect.
- In my own work that has been completed though, Dyrt is the game that relies most notably on zones (please note that Dyrt is the only RPG I ever wrote using TeddyBear, as Star Story, The Fairy Tale REVAMPED and 63 Fires of Lung were made with Kthura in stead). Without zones the game would even not have been possible in the form it was created in. In Dyrt zones are responsible for a few things:
  - The area numbers you see on screen which I used for reference in my official walkthrough, are actually just the zones in the zone layer attached to each map.
  - Some areas are visible, others are not. What is visible and what is not? Three guesses, how this was determined... Yup... zones.
  - Now I've used two ways to make events happen. In RPG creation (and also in Point-And-Click adventures), events are not the same is in general programming (that SDL programmers in particular have been working with). In story games, Events are scenario events. When people start talking for some reason, or when traps trigger, and that sort of thing. Some just happen by cleverly placed objects on my object map, but particularly when entering large areas objects are far from practical the way TeddyBear uses them, so there zones could do the job. I just scripted the way that way that scenario events would trigger as soon as the hero would either enter or leave (and on rare occasion even move around in) a zone. 

What zones can do solely lies in your hands as a programmer. TeddyBear only provides the feature, how you use it is up to you.

# Selecting a zone

Well you can just go up and down with the arrows just as in the zone tab. You don't have to select a texture (it's not even possible), you can type a name for a zone if you desire, but there is no need for it. And you can draw the zones, all the same as in the Layer tab. The editor will show you which area is marked as which zone, but only as long as the toolbox has been set to the Zone tab. This (of course) for not making editing objects and regular zones into hell because of zones. 

# Can I use multiple zone layers?

Of course, you can! Why not! If you think you need that. TeddyBear has been set up to provide this. Please note, that you will only see the zone layer you are editing. This to prevent any further confusion. If you just prefix multiple zones with "Zone_" in the wizard or your project file TeddyBear will just handle it... No problem there, my friend.

# Am I required to use zones?

Of course not. My game Cynthia Johnson, which was also made with TeddyBear has no zone layers, since the kind of game that is simply didn't need them.