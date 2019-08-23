Instead of creating and editing emotes in the files, there is now a menu in game for modifying Emotes.

While I hope to have it as simple and self explanatory as possible, I know it can be a bit jumbled, especially at first glance.

If you are an Admin, click create emote _(emotes.build.create)_<br>
First thing you'll want to change is the Emote Name, which is the first item in the screen.<br>
When you click the icon, it will close the window and you will be instructed to type the Emote Name into chat.<br>
Once you do this and hit enter, the window will open again, and the Display name, permission, and command will be automatically populated. If you want to change any of them from the default, simply click on them and type what you want them to be into chat.<br>
The display name supports color and format codes, so you can make it look good for the Emotes Menu.

Once you've settled on a name, display name, command, and permission node, we need to move on to the Messages.<br>
Same as before, when you click on these it will get you to type the message into chat.<br>
You can use placeholders here for these messages:<br>
%player% - The Display Name of the player using the emote (If they have any nickname or prefixes set, these may be displayed too<br>
%playername% - This is just the players name, no nicknames or prefixes<br>
%target% - This is the name of the targeted player, and will obviously only work with the targeted emote message

Once you get the messages in you can go through the rest of the settings and modify them to your liking.<br>
The Action bar and Hologram will require ActionBarApi and HolographicDisplays

For effects, particles, and item splash they all have sub-menus, and have all of the options there for anything within those menus.

Once you're done, just click save and it'll be ready to use right away!

***

If you are a normal player, you can make a suggested emote the same way by clicking Suggest Emote _(emotes.build.suggestion.create)_ and then an admin can approve it in the View Suggestions menu _(emotes.build.suggestion.approve)_

***

Emote Approval works the same was as editing an Emote. If you're working on and emote, or editing an emote, clicking an emote to edit/approve from the suggestion window will overwrite any changes. <br>
Once you're done changing the emote as an admin you can click save, the same way you would with a normal emote.