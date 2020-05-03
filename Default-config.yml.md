<pre><code>
#  ______   __      __    ___    ________   ______    _____
# |  ____| |  \    /  |  /   \  |__    __| |  ____|  |     |
# | |__    |   \  /   | |  |  |    |  |    | |__     |  \__|
# |  __|   |    \/    | |  |  |    |  |    |  __|    |__   |
# | |____  |  |\  /|  | |  |  |    |  |    | |____   |  \  |
# |______| |__| \/ |__|  \___/     |__|    |______|  |_____|
#

debug: false

## How long a player without the bypass permission node must wait between uses of emotes!
emote-cooldown: 5
## Only see your own emotes (Not sent to the server)
only-see-own: false
## When the above is false, this does nothing, if it's true, this being true will allow the target to see the emotes as well
target-see-emote: true
## All actions now use this number for how long they last.
## (Action bar, Face, Holograms)
emote-length: 4
show-all: true
blocked:
  material: GRAY_DYE
  ## This lore will be ADDED to the tagline that the emote uses
  lore:
    - "&cNo Permission!"
    - "&cPurchase Emotes with /buy"
category:
  use: true
  list:
    summer:
      slot: 12
      material: "pufferfish"
      amount: 1
      name: "&eSummer Emotes"
      lore:
        - "&aAll of the Summer Emotes!"
        - "&7%available%/%all%"
    christmas:
      slot: 13
      material: "HEAD:santa"
      amount: 1
      name: "&cChristmas Emotes"
      lore:
        - "&aAll of the Christmas Time Emotes"
        - "&7%available%/%all%"
    actions:
      slot: 14
      material: "rabbit_foot"
      amount: 1
      name: "&bActions/Emotions"
      lore:
        - "&aEmotes to show actions and emotions"
        - "&7%available%/%all%"
    default:
      slot: 22
      material: "chest"
      amount: 1
      name: "&3The Rest!"
      lore:
        - "&aAll of the other Emotes!"
        - "&7%available%/%all%"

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
  # Also note, if this is lower than emote-length, emotes will replace the first before it has ended
  cooldown: 5
  
interact-menu:
  use: false
  shift-right-click: true
  right-click: true
    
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
  ## Player Emotes Pro replaces the helmet after the emote-length expires if you have this on.
  replace-helmets: false

particles:
  use: true
  radius: 50
  
holograms:
  use: true
  
item-splash:
  use: true
</code></pre>