Instead of creating and editing emotes in the files, there is now a menu in game for modifying Emotes.

While I hope to have it as simple and self explanatory as possible, I know it can be a bit jumbled, especially at first glance.

If you are an Admin, click create emote _(emotes.build.create)_<br>
First thing you'll want to change is the Emote Name, which is the first item in the screen.<br>
When you click the icon, it will close the window and you will be instructed to type the Emote Name into chat.<br>
Once you do this and hit enter, the window will open again, and the Display name, permission, and command will be automatically populated. If you want to change any of them from the default, simply click on them and type what you want them to be into chat.<br>
The display name supports color and format codes, so you can make it look good for the Emotes Menu.<br>
Next we'll look at the Category. These are setup in your config, and by default, all emotes are in the "default" category. If you don't use categories, you can skip this step, but if you do, just click this, and enter in chat the name of the category you wish to use. <br>
Lastly, before moving on to the actual effects of the emote, we'll look at the slot. By default it will be -1. This simply means it won't take a specific slot, and will go into the an available one after the emotes that specify slots are placed. You can click on this and set a slot. Remember, slot numbers start at 0, not 1.<br>

Once you've settled on a name, display name, command, permission node, category, and slot, we need to move on to the Messages.<br>
Same as before, when you click on these it will get you to type the message into chat.<br>
You can use placeholders here for these messages, or any placeholder from PlaceholderAPI:<br>
%player% - The Display Name of the player using the emote (If they have any nickname or prefixes set, these may be displayed too<br>
%playername% - This is just the players name, no nicknames or prefixes<br>
%target% - This is the name of the targeted player, and will obviously only work with the targeted emote message<br>

Now that we have our messages and a general idea of the emotes theme, we can create a Tag Line.<br>
On the menu under the spot for the icon, there is an icon to put in the emotes tag ling. This will be what is shown in the emotes menu to players.<br>

Once you get the messages in you can go through the rest of the settings and modify them to your liking.<br>
The Action bar and Hologram will require ActionBarApi and HolographicDisplays

For effects, the menu gives you some options for different effects to have happen with the emote.<br>
You have a couple of toggles here. You can have a beam of harmless lightning strike down on the player, and a group of bats burst from the player. You can also toggle if the player will glow during the emote or not.<br>
Then you have an option titled health. This allows you to add or take away health from a player when they use the emote, and the same goes for hunger. The original health won't come back, so this feature could be used to heal a player that uses a /heal emote or something.<br> 
Next up is potion effects. You can set the strength and type with the two icons. They'll both close the menu and prompt you in chat to give an answer.<br>
After that is the hunger icon, which is the same thing as the health, just for hunger.<br>
Then we have the command effect. This is probably the most useful effect, simply because it allows the plugin to link up in one way or another with pretty much every plugin. The command uses the console to send the command, and uses %player% as the placeholder for the players name.<br>

The Particles menu has 3 submenus, but the color one is only used if your chosen particle has that option.<br>
We'll start with Particle Style, in the middle.<br>
As of writing this there are 14 particle effects, with some of them being static versions of the animated ones. There are 2 that do not need a particle type set, these are Explosion and Rain. The rest of them will use the particle type that we'll set up next.<br>
When you click Particle Type, it will close the window and prompt you to write into chat what particle you want. In that prompt you'll also be given a link that will show you the list of all of the particle types. Simply type in the name of the particle you want, and it'll be added. If it's one of the ones like Redstone or Spell, you'll be able to add a color as well. To do this, we just use the 3rd menu in the particle menu, for color.<br>
In the color menu you'll have several options for the color, but then there is another option for a complete rgb input, so you can get even more specific.<br>

Next up we have Item Splash.<br>
First option in the Item Splash menu is the Splash Style.<br>
As of writing this, we have 3 styles. Rain, Circle, and Trail. Simply type in chat the one you want to use, or none, and we'll move on to the next thing.<br>
Next up is the material to be used. This one is the same as when you select the icon for the emote, it just asks you for a material in the chat.<br>
The next icon is for material data. If you are post 1.13 you won't need to use this, if you are still using a version before 1.13 and you want a specific color of wool or anything else that uses data, click on this and type in the data number you want.<br>
Next are the toggles for glowing and enchanted. These just give the Item Splash a couple more options so you can customize it to the exact way you want.<br>

Lastly we have Armor Stands!<br>
These were added in PlayerEmotesPro 2.5 so if you haven't updated yet, you'll have to do that first before using these.<br>
Click on the Armor Stand Menu. If you're on 2.5 or 2.5.0.1 you'll have the option right away to select the armor stand gesture you wish to use. Simply click on the one you want, and you're done. <br>
If you're on 2.5.1+ you'll be brought to a menu where you can equip any items you want to the armor stand. Bring an item from your own inventory and click on a slot with it. The menu will copy what it needs, and your item will return to your inventory.<br>
There are also a couple of options for making the armor stand glow and make it a mini armor stand.<br>
Once you've got those things configured how you like, click on the armor stand icon to select your gesture.<br>


Once you're done, just click the Create or save button and it'll be ready to use right away!

***

If you are a normal player, you can make a suggested emote the same way by clicking Suggest Emote _(emotes.build.suggestion.create)_ and then an admin can approve it in the View Suggestions menu _(emotes.build.suggestion.approve)_

***

Emote Approval works the same was as editing an Emote. If you're working on and emote, or editing an emote, clicking an emote to edit/approve from the suggestion window will overwrite any changes. <br>
Once you're done changing the emote as an admin you can click save, the same way you would with a normal emote.