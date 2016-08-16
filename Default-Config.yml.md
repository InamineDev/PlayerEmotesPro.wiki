#  ______   __      __    ___    ________   ______    _____
# |  ____| |  \    /  |  /   \  |__    __| |  ____|  |     |
# | |__    |   \  /   | |  |  |    |  |    | |__     |  \__|
# |  __|   |    \/    | |  |  |    |  |    |  __|    |__   |
# | |____  |  |\  /|  | |  |  |    |  |    | |____   |  \  |
# |______| |__| \/ |__|  \___/     |__|    |______|  |_____|
#


## How long a player without the bypass permission node must wait between uses of emotes!
emote-cooldown: 5


## This requires Action Bar API
action-bar:
  use: false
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
  # Also note, if this is lower than time, emotes will replace the first before it has ended
  cooldown: 5

## Only see your own emotes (Not sent to the server)
only-see-own: false
## When the above is false, this does nothing, if it's true, this being true will allow the target to see the emotes as well
target-see-emote: true

## Set to true if you use Spigot 1.9, set to false if you use 1.8 (Used for checking hands)
version-1point9: false

## When use is set to true, all inventories in the plugin will fille empty slots with the item listed in item
items-in-empty-slots:
  use: true
  item: "160"
  data: "3"
  ## menus that you don't want filled with items! use ( typeselect pickplayer selfemote otheremote )
  exlude:
    - pickplayer


## Use the item set below to open the Emotes Menu
use-item: true
## This will give a player the item when they join IF THEY DON'T HAVE ONE
## There is also 2 in game commands to give the item, one forces them to take the item, 
## one gives them they item if they don't have it. This doesn't handle dropping the item
## and relogging, simply gives the player the item if it isn't in their inventory
give-item: true
## The item the player should be using to open the menu
item-material: "EMERALD"
## The name for the item (Supports color codes like &1 and &o)
item-name: "&6Emotes"
## The lore that should be given to the item! (Also supports color codes)
item-lore:
  - "&6&oClick me to open"
  - "&6&othe &6&lEmotes Menu"
  

## toggle the use of sound effects
use-sound: true
## Used for emotes without a defined sound and emotes with a broken sound!
## Sounds for 1.9 https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html
## Sounds for 1.8 http://docs.codelanx.com/Bukkit/1.8/org/bukkit/Sound.html
default-sound: "ENTITY_VILLAGER_YES"
## If this is true, the target of an emote will hear the sound, keep in mind players could abuse this.
target-sound: false

## This is the Heads/Faces section! Turn features on/off here!
face:
  use: false
  ## Set the default head that all emotes that are not listed under faces will use.
  default: none
  ## This option allows you to stop the plugin from putting a head on someone with a helmet
  ## Player Emotes Pro replaces the helmet after 3 seconds if you have this on.
  ## The only time this would be a problem is if the server crashes.
  replace-helmets: false


## This turns Venture Chat Compatability on, so you can add more control to who sees emotes!
use-venturechat: false
venturechat:
  use-whitelist: false
  whitelist:
    - global
    - 'local'
    - "VIP"

## Turns particles on or off
use-particles: true
## if this is true, particles will be seen by all players on the target and player using the emote
## if it is false, only the target and the player using the emote will see the particles!
global-particles: true
## Choose the default particle effect (none, happy_swirl, heart_swirl, hearts_heart, explosion, rain, ground_ring) More to be added
# none makes the emote not use any effect, including the default. This makes it so you can pick and choose which ones get to make effects
# meaning if you have common emotes, you can remove the effect from them below!
default-particle: "hearts_heart"
## How far a player should be from someone involved in an emote if global is enabled.
particle-radius: 50
## If the target should have the particle effect as well!
target-particle: true

## Define sounds here for custom AND default emotes!
sounds:
  highfive: "BLOCK_SLIME_PLACE"
  hug: "ENTITY_VILLAGER_AMBIENT"
  flirt: "ENTITY_CAT_PURREOW"
  dance: "RECORD_BLOCKS"
  smile: "ENTITY_CAT_PURR"
  bark: "ENTITY_WOLF_AMBIENT"
  cry: "ENTITY_WOLF_HURT"  
  eat: "ENTITY_PLAYER_BURP"
  cheer: "ENTITY_FIREWORK_LAUNCH"
  punch: "BLOCK_SLIME_PLACE"
  
particles:
  highfive: "happy_swirl"
  hug: "heart_swirl"
  flirt: "hearts_heart"
  cheer: "explosion"
  eat: "rain"
  kiss: "none"
  
faces:
  highfive: "HAPPY"
  cry: "saD"
  cheer: 'hAppY'
  punch: "mad"
  