`world_info` contains some additional things used by Python (Archipelago-facing) side of the APWorld.

While `world_info` is technically optional, it is usually a good idea to at _least_ specify a description, and perhaps some World Options as well.

## Overview

### `description`

This is the description of the game, as would be displayed on the "Supported Games" page on archipelago.gg. It is usually a good idea to fill this out with some basic information about the game. At some point, the description might also be displayed in the launcher, though this is currently not the case.

The description may either be written out with a single string, or as an array of strings. If the latter is used, a new line is implicitly placed after every string.

Examples:
```jsonc
"description": "This is a simple, one line description."
```
```jsonc
"description": [
  "DOOM II: Hell on Earth is a first-person shooter released by id Software in 1994.",
  "The sequel to DOOM (1993), it introduces the Super Shotgun, and has larger levels and",
  "a significantly larger, more balanced monster bestiary."
]
```

### `item_pool_ratio`

This structure controls how filler items are placed in the world. For each of the five main difficulties, where 1 is "I'm too young to die" and 5 is "Nightmare!" (or their equivalents, if changed), `helpful` is the percentage of the item pool that is filled with helpful items, and `random` is the percentage of the item pool filed with random unweighted helpful or junk items.

Example:
```jsonc
"item_pool_ratio": {
  "1": {"helpful": 42, "random": 8},
  "2": {"helpful": 39, "random": 6},
  "3": {"helpful": 33, "random": 3},
  "4": {"helpful": 29, "random": 1},
  "5": {"helpful": 29, "random": 1}
},
```

### `helpful_item_weight`

This object contains a weighted list of items, used to determine what "helpful" items should be placed in the seed. An item with a higher weight is more likely to be selected than an item with a lower weight.

Item names are used as the keys, while the integer weights are used as the values. While _any_ non-unique item name can be used as a "helpful" item, it is best to stick to items that are either filler, or useful.

Example:
```jsonc
"helpful_item_weight": {
  "Armor": 10,  // . . . . 63% chance to be selected ( 10 chances / 16 total )
  "Mega Armor": 5,  // . . 31% chance to be selected ( 5 chances / 16 total )
  "Invulnerability": 1  //  6% chance to be selected ( 1 chance / 16 total )
}
```

### `world_options`

TODO

Example:
```jsonc
"world_options": [
  {"name": "Difficulty", "preset": "Doom"},  // Difficulty should *always* be present
  {"name": "Start with Maps" },
  {"name": "Capacity Upgrades" },
  {"name": "Custom Ammo Capacity" }
]
```

### `hooks`

There are occasions where some extra code specific to this game may need to be inserted into the APWorld; for instance, workarounds for restrictive starts.  Hooks provide a way to accomplish this.  Note that this also gives you an unprecedented ability to break your APWorld if you aren't careful; with great power comes great responsibility.

The following hooks are available:
* `class` (rarely used; for creating extra arbitrary methods or class vars)
* `extra_connection_requirements` (rarely used; for creating additional options/restrictions for connections)
* `create_item` (for changing/overwriting an item's information or settings as it's being created)
* `generate_early` (for basically anything; usually used to handle easing restrictive starts or custom options)
* `create_regions` (for modifying the world's region information)
* `set_rules` (rarely used; for changing rules on the fly)
* `create_items` (for modifying the item pool before it's finalized)
* `fill_slot_data` (rarely used; for adding additional information to the game's slot data)

Example:
```jsonc
"hooks": {
  "generate_early": [
    "# If soloing MAP21-MAP30, we need to mark a weapon as early to help generation succeed",
    "if self.solo_episode(3):",
    "    early_weapon = self.random.choice([\"Super Shotgun\", \"Plasma Gun\"])",
    "    self.multiworld.early_items[self.player][early_weapon] = 1"
  ]
}
```

## World Option Details

TODO