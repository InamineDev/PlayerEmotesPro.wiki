Please note that this guide is only for Emotes Pro users, and the information in the guide will add nothing to the free  version, as these things are not in the free version.

Before you start trying to set up any of these things, first make sure they're enabled. To do so, go into the config.yml, and scroll until you see these options (they may not all fit onto the same area on your screen)

<pre><code>
sound:
  use: false
  ## If this is true, the target of an emote will hear the sound, keep in mind players could abuse this.
  target: false

face:
  use: false
  ## This option allows you to stop the plugin from putting a head on someone with a helmet
  ## Player Emotes Pro replaces the helmet after the emote-lenght exprices if you have this on.
  replace-helmets: false

particles:
  use: false
## if this is true, particles will be seen by all players on the target and player using the emote
## if it is false, only the target and the player using the emote will see the particles!
  global: true
## If the target should have the particle effect as well!
  target: true
  radius: 50
  
holograms:
  use: false
</code></pre>

Change the use values to true for each of the features you want to use. 

Once you've done that, go to each of the files according to the features you just enabled, so if you enabled all 4, go into faces.yml, holograms.yml, sounds.yml, and particles.yml. (Each file links to the default version of each file)

Each of the files are set up the same, but each one takes a different value, below are specifics for those files.

### Faces.yml:
This files takes the name of the face you wish to use after the name of the emote, for example:
<pre><code>
default: none
bow: smile
applaud: anim_gift
eat: sandwich
</code></pre>
The default value is what should be used for all emotes not listed. The string "none" can be used for default and for any emote you chose.
The setup above would make it so using the bow emote would give you the smile face. The applaud emote would give you the animated gift opening face, and the eat emote would make your head a sandwich. Any other emote will show no face, because the default is set to none.

### Holograms:
This file takes the string you would like to place above a players head. Try to keep this as short as possible. This takes color and format codes. It also requires HolographicDisplays in order to function.
<pre><code>
bow: "&3*Bows*"
eat: "&6&lOM NOM NOM"
</code></pre>
Since a default isn't used for holograms, only the emotes used here are affected.
The bow emote will make the player using it have a hologram above their head saying "Bows" with the &3 color code (blueish)
The Eat emote will put "OM NOM NOM" above the players head in gold, and in bold.

### Sounds:
This file takes sounds from Minecraft itself, so for this, you must use the spigot sounds. Make sure you use the sounds for the version you're using. The most recent versions can use this link for sounds: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html
<pre><code>
default: BLOCK_METAL_BREAK 
bow: ENTITY_FIREWORK_LAUNCH 
eat: ENTITY_PLAYER_BURP 
</code></pre>

### Particles:
This file takes the prenamed particles from Emotes Pro. The names can be found on the project page.
This is not case sensitive.
<pre><code>
default: hearts_heart
bow: happy_swirl
eat: snow_egg
</code></pre>
This will make all emotes that are not Bow or Eat have the hearts_heart particle effect, since it's the default. You can, like with sounds and faces, use the "none" tag for both default and for specific emotes, based on how you want to use it.
The bow emote will make a swirl around the player using the happy villager particle.
The eat emote will make an egg appear around the player made out of snow.
