## Required Fields

### `short_name`

This is a short, unique name for your game, used to identify the game throughout ap_gen_tool and APDoom. This affects where the logic files will be saved, where player's save files will be kept, and what the command line option to play this game will be, among many other things. The name of the wad file will generally suffice here.

Examples:
```jsonc
"short_name": "doom"
```
```jsonc
"short_name": "zone300"
```

### `full_name`

This is the full name of the game, complete with subtitles. It is shown in the launcher when selecting a game.

Examples:
```jsonc
"full_name": "Doom (1993)"
```
```jsonc
"full_name": "Zone 300"
```

### `ap_name`

This is the name that Archipelago will refer to the world by. It should not contain subtitles, but for PWADs it _should_ contain the name of the base game along with the name of the PWAD itself.

Examples:
```jsonc
"ap_name": "DOOM 1993"
```
```jsonc
"ap_name": "DOOM II - Zone 300"
```

### `ap_world_name`

This is what the resulting APWorld file will be named after it is generated; don't include the ".apworld" extension. For the sake of quickly determining what the base game for each world is, I like to use the short name of the base game, followed by the short name of the game being worked on; but you can use some other naming scheme if preferred.

Examples:
```jsonc
"ap_world_name": "doom1993"
```
```jsonc
"ap_world_name": "doom2_zone300"
```

### `iwad`

This is the IWAD that your game needs to function. For most games, this will be the name of the WAD of the base game; "DOOM.WAD" for Doom 1993, "DOOM2.WAD" for Doom 2, etc. If your game is entirely standalone and does not rely on _any_ other game's assets to function (e.g. HacX, REKKR, Chex Quest), then that game's WAD file _is_ the IWAD, and should be used here.

Examples:
```jsonc
"iwad": "DOOM.WAD"
```
```jsonc
"iwad": "chex3v.wad"
```

### `episodes`

This structure contains information about all episodes in your game, including information about all maps contained within them. See [[Episode Structure]].


***


## WAD-Related Fields

These fields are optional, but are extremely likely to be important to making new games, so they've been separated out from the rest.

### `required_wads`

Any additional files that your game must have in order to function should be placed here; either as a string, if only one file is necessary, or as an array of strings if more than one file is necessary. Ordering is important; APDoom will load files in the order that you specify here.

Examples:
```jsonc
"required_wads": "zone300.wad"
```
```jsonc
"required_wads": ["STRAIN.WAD", "STRAIN.DEH"]
```

### `optional_wads`

Any additional files that your game would like to have automatically loaded, but are not required for the game to function; for example, community music packs. WAD files in here should _not_ modify the game's maps, as that could cause issues.

Example:
```jsonc
"optional_wads": "nrftl_midipack_prboomplus.wad"
```

### `included_wads`

Any additional files that should be bundled inside the APWorld itself and automatically loaded. The intended use case for this is if you need to create additional graphics, music, scripts, etc. specifically for this APWorld; by creating a new WAD file with those additions and placing its name in here, it will be included inside the APWorld and automatically loaded without players needing to download any additional files.

Example:
```jsonc
"included_wads": "MyExtraGameData.wad"
```


***


## Optional Fields

### `settings`

An extra settings object that enables some additional behaviors if desired. The following options are available:

- `extended_names`: If set to true, the given "name" of each location in ap_gen_tool will be appended to the name of every location in Archipelago. This makes location names a little longer, and is a considerable amount of work, but tends to ease player confusion about which check is which.
- `check_sanity`: If set to true, Checksanity will be available as an option in your world, and you will be able to disable locations by marking them as for Checksanity only. Recommended for games with excessively high location counts like Heretic.

Example:
```jsonc
"settings": {
  "extended_names": true
}
```
### `class_name`

Changes the name prefix given to classes inside of the APWorld. The default name is fine for almost all use cases, but this exists for the purpose of managing worlds that are core-verified in Archipelago.

Example:
```jsonc
"class_name": "Doom1993"
```

### `authors`

This is... your name! Or, optionally, you may put an array of names here, if more than one person is working on your game.

Whatever name (or names) you put here are saved in the APWorld manifest. The launcher will also display them when selecting a game.

Examples:
```jsonc
"authors": "Kaito Sinclaire"
```
```jsonc
"authors": ["Daivuk", "Kaito Sinclaire", "Devil's Advocado"]
```

### `location_doom_types`

This is a list of key-value pairs, containing the doomednum of every item that should be included in the randomizer, and the name of that item that will be used when generating locations. This list determines what locations will be available in your world. A reasonable default list for the IWAD in use will be provided if omitted.

Example:
```jsonc
"location_doom_types": {
  "5": "Blue keycard",
  "40": "Blue skull key",
  // Skipping many entries for brevity...
  "2001": "Shotgun",
  "2026": "Computer area map"
}
```

### `game_info`

Extra information used to customize aspects of gameplay. See [[Game Info Structure]].

### `world_info`

Extra information used to help customize the generated APWorld. See [[World Info Structure]].

### `items`

TODO

### `rename_lumps`

TODO (rarely used)

### `map_tweaks`

TODO

### `level_select`

TODO