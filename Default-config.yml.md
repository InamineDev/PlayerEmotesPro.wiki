<pre><code>
#  ______   __      __    ___    ________   ______    _____
# |  ____| |  \    /  |  /   \  |__    __| |  ____|  |     |
# | |__    |   \  /   | |  |  |    |  |    | |__     |  \__|
# |  __|   |    \/    | |  |  |    |  |    |  __|    |__   |
# | |____  |  |\  /|  | |  |  |    |  |    | |____   |  \  |
# |______| |__| \/ |__|  \___/     |__|    |______|  |_____|
#


## How long a player without the bypass permission node must wait between uses of emotes!
emote-cooldown: 5
## Only see your own emotes (Not sent to the server)
only-see-own: false
## When the above is false, this does nothing, if it's true, this being true will allow the target to see the emotes as well
target-see-emote: true
## All actions now use this number for how long they last.
## (Action bar, Face, Holograms)
emote-length: 4

## This requires Action Bar API
action-bar:
  use: true
  ## How long the emote stays on the action bar for
  time: 3
  ## When this is false, only those with emotes.actionbar will have their emotes in the action bar
  all-emotes-use: false
  ## This option is if you want the entire server (with emotes.hear) to see the emote in action bar
  broadcast: true
  ## When the broadcast option is false, these two option give you control over who should see it
  sender-see: true
  target-see: true
  ## While setting the below to 0 would work, this makes things more efficient!
  use-cooldown: false
  ## Time between each emote (This will not create a queue of any sort, if you use an emote during that cooldown, it will not do anything in the action bar
  # Also note, if this is lower than emote-lenght, emotes will replace the first before it has ended
  cooldown: 5

## When use is set to true, all inventories in the plugin will fill empty slots with the item listed below
fill-gui:
  use: true
  item: "160"
  data: "3"
  ## menus that you don't want filled with items! use ( typeselect pickplayer selfemote otheremote )
  exlude:
    - pickplayer

item:
  use: false
  ## This will give a player the item when they join IF THEY DON'T HAVE ONE
  ## There is also 2 in game commands to give the item, one forces them to take the item, 
  ## one gives them they item if they don't have it. This doesn't handle dropping the item
  ## and relogging, simply gives the player the item if it isn't in their inventory
  give: true
  material: emerald
  name: "&6Emotes"
  lore:
    - "&6&oClick me to open"
    - "&6&othe &6&lEmotes Menu"
    
venturechat:
  use: false
  use-whitelist: false
  whitelist:
    - global
    - 'local'
    - "VIP"
    
sound:
  use: true
  ## If this is true, the target of an emote will hear the sound, keep in mind players could abuse this.
  target: false

face:
  use: true
  ## This option allows you to stop the plugin from putting a head on someone with a helmet
  ## Player Emotes Pro replaces the helmet after the emote-length exprices if you have this on.
  replace-helmets: false

particles:
  use: true
## if this is true, particles will be seen by all players on the target and player using the emote
## if it is false, only the target and the player using the emote will see the particles!
  global: true
## If the target should have the particle effect as well!
  target: true
  radius: 50
  
holograms:
  use: true
</code></pre>