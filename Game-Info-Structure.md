Note that the `game_info` object is entirely optional; anything that you do not specify here will be given reasonable defaults based on the IWAD for your game. You only need to add this structure if your game makes substantial edits to the way the base game works, e.g. if it edits weapons or monsters using a DEHACKED patch.

# Overview

The following fields are present in the `game_info` structure:

## `starting_health`

Changes the amount of health that the player starts with when respawning, or on a new game. The default is 100 for all games.

Example:
```jsonc
"starting_health": 200
```

## `starting_armor`

Changes the amount of armor that the player starts with when respawning, or on a new game. This is handled as if the player picked up this many armor bonuses immediately when spawning, so it will always be the weakest available armor in your game. The default is 0 for all games.

Example:
```jsonc
"starting_armor": 100
```

## `pausepic`

Sets the background graphic that will be shown when the user opens the Main Menu.  This should either be `null`, or a string that corresponds to an (ideally) 320x200 graphic lump present in either the IWAD or one of your PWADs.  If set to `null`, no background image will be drawn and the last frame of gameplay will be shown behind the Main Menu.

Examples:
```jsonc
"pausepic": null
```
```jsonc
"pausepic": "INTERPIC"
```

## `goalmenuflat`

Sets the background graphic that gets used for the Goals and EnergyLink menus.  This should either be `null`, or a string that corresponds to a Doom Flat present in either the IWAD or one of your PWADs.  If set to `null`, neither of these menus will draw a background of their own, either reusing the `pausepic` background or showing the last frame of gameplay.

Examples:
```jsonc
"goalmenuflat": null
```
```jsonc
"goalmenuflat": "SLIME01"
```

## `levelselect_music`

Sets the background music that plays on the level select screen, if the player has the "Play Music on Level Select" option enabled.  This should be a string that corresponds to a music lump in either the IWAD or one of your PWADs.

Examples:
```jsonc
"levelselect_music": "D_E1M1"  // Doom 1993
```
```jsonc
"levelselect_music": "D_RUNNIN"  // Doom II
```
```jsonc
"levelselect_music": "MUS_E1M1"  // Heretic
```

## `obituaries`

An object containing all obituary messages, used as the death "reason" when a player with DeathLink enabled sends a death. The key should be a comma-separated list of obituary tags, and the value should be the message shown to the player and sent to the server. The literal string `%YOU%` inside of the message will be replaced with the player's name.

Detailed information about what obituary tags are available can be found below at [Obituaries and Obituary Tags](#obituaries-and-obituary-tags).

Example:
```jsonc
"obituaries": {
  "SOURCE_DOOMEDNUM_3004": "%YOU% was killed by a zombieman.",
  "SOURCE_DOOMEDNUM_3003,MELEE": "%YOU% was ripped open by a Baron of Hell.",
  "SOURCE_DOOMEDNUM_3003,MISSILE": "%YOU% was bruised by a Baron of Hell.",
  "SUICIDE,INFLICTOR_MOBJTYPE_33": "%YOU% should have stood back.",
  // Many other entries removed for brevity
}
```

## `ammo`

An array of objects, each object containing a `name` and a `max` field. The name field is mostly used as a reference for other game info structures, but the max field directly controls the player's default maximum ammo capacity for that ammo type.

**NOTE:** For Doom 1993 and Doom 2, the positions of Energy Cells and Rockets are inverted; Energy Cells are the third ammo type, and Rockets are the fourth.

Example:
```jsonc
"ammo": [  // Ammo for Doom 1993 and Doom II
  {"name": "Bullets", "max": 200},
  {"name": "Shells", "max": 50},
  {"name": "Energy Cells", "max": 300},
  {"name": "Rockets", "max": 50}
]
```

## `weapons`

An array of objects, each object containing a `name` field, and optionally `ammo_type` and `starting_ammo` fields. The name field may be used in the future for a weapon carousel display when switching weapons. The ammo type and starting ammo fields, used together, will give the player that much ammo when respawning, if they both have that weapon available and their ammo total is less than that value.

Example:
```jsonc
"weapons": [  // Weapons for Doom 1993 and Doom II
  {"name": "Fist"},
  {"name": "Pistol", "ammo_type": "Bullets", "starting_ammo": 50},
  {"name": "Shotgun", "ammo_type": "Shells", "starting_ammo": 30},
  // Remaining entries excluded for brevity
]
```

## `monsters`

An object containing the keys `small`, `medium`, `big`, and `boss`; each key's value being an array containing an unlimited number of integer values (doomednums). Any or all of these keys may be omitted. This is used for Monster Rando to control which monsters are randomized by it, and to group monsters together by relative toughness.

**NOTE:** An array with only one monster type is still useful; that monster may still be shuffled around the level. A monster that's been omitted entirely will not be subjected to Monster Rando at all.

Example:
```jsonc
"monsters": {  // Monsters for Doom 1993
  "small": [3004, 9, 3001],  // Zombieman, Shotgunner, Imp
  "medium": [3002, 58, 3006, 3005],  // Demon, Spectre, Lost Soul, Cacodemon
  "big": [3003],  // Baron of Hell
  "boss": [16, 7]  // Cyberdemon, Spider Mastermind
}
```

## `pickups`

An object containing the keys `small`, `medium`, and `big`; each key's value being an array containing an unlimited number of integer values (doomednums). Any or all of these keys may be omitted. This is used for Pickup Rando to control which pickups are randomized by it, and to group pickups together by relative usefulness.

Example:
```jsonc
"pickups": {  // Pickups for Doom 1993 and Doom II
  "small": [2015, 2014],  // Health bonus, Armor bonus
  "medium": [2011, 2008, 2007, 2047, 2010],  // Stimpack, 4 shotgun shells, Clip, Energy cell, Rocket
  "big": [2048, 2046, 2049, 17, 2012]  // Box of bullets, Box of rockets, Box of shotgun sells, Energy cell pack, Medikit
}
```


# Obituaries and Obituary Tags

TODO