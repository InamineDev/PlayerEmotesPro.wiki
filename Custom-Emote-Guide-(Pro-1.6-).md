This guide is only for versions of Emotes PRO 1.6 and above. If you're using a lower version or you are using the free version, use the other guide.

Player Emotes Pro 1.6+ - How to Create Custom a Emote
This guide will show you how to set up your own Custom Emote with Custom Emotes PRO.

First off, close Notepad. Don't use that. Use Notepad++ or Notepadqq for yml files.
When you see something surrounded with pipes, like |this|, use the string inside the pipes. If something is surrounded in pipes and double quotes, like |"this"| include the quotes.

1. Open up custom.yml in Notepad++. This is found in /plugins/EmotesPro.

Add "yay" to the list

2. Create a new entry under |Custom| named |yay| (It's case sensitive).

3. Create a permission for the emote, by making an entry under |yay| called |permission:|. We'll make the permission |"emotes.use.yay"| so the whole entry should look like

<pre><code>Custom:
  yay:
    permission: "emotes.use.yay"</code></pre>

4. Next let's add the messages to this emote! First we'll add the self emote message. Make an entry under yay again, this time called |self|.
Create a message for the emote. You can use color and format codes with the & symbol. We'll make the message just |"&3%player% says: Yippeee!"|
Your Emote should look like this so far:
<pre><code>Custom:
  yay:
    self: "&3%player% says: Yippeee!"
    permission: "emotes.use.yay"
</code></pre>

While we're here we'll also add the targeted message called |other|. It's the same process as the last one, we just have the ability to use a place holder for the target as well. We'll make the message: |"%player% cheers for %target%"|.
The Emote is now complete. The whole thing should now look like:

<pre><code>Custom:
  yay:
    self: "&3%player% says: Yippeee!"
    other: "&3%player% cheers for %target%"
    permission: "emotes.use.yay"
</code></pre>

5. Now, there's still more we can do to make this the most custom experience EVER! You can save and close custom.yml at this point. Open up the sounds.yml, faces.yml, holograms.yml, and particles.yml. 
If you want to add a sound to this emote, add |yay: "RECORD_BLOCKS"| to the sounds.yml file. 
The sounds are simply those from Minecraft, and can be found here: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html 
Let's also give yay the happy_swirl particle and the animated winky face as well as a hologram saying |YAAAAY|
Inside of particles.yml, enter |yay: "happy_swirl|
In faces.yml, add |yay: "anim_wink"|
In the holograms.yml file, put in |yay: "YAAAAY"| (You can use color and format codes)


If you have an error, check the formatting, check the errors in your console, and if you still have issues, feel free to contact me on spigotmc.org.