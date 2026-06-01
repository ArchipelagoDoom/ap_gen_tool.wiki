Throughout the course of these beginner tutorials, we are going to be creating an APWorld for the PWAD [Zone 300](https://www.doomworld.com/idgames/levels/doom2/megawads/zone300) as an example.

To create a new game, create an empty Json file inside the `/games/` folder. To start out with, we are going to add only the barest minimum fields that we need to create a functional world.


***


# Names

The following fields merely tell Archipelago, ap_gen_tool, and APDoom what the name of your game is in various ways.

## `short_name`

This is a short, unique name for your game, used to identify the game in ap_gen_tool and APDoom. This affects where the logic files will be saved, where player's save files will be kept, and what the command line option to play this game will be, among many other things. The name of the wad file will generally suffice here.

For our example game, we'll give it a short name of "zone300", matching the name of the WAD file.

## `full_name`

This is the full name of the game, complete with subtitles. (e.g. "Doom II: Hell on Earth".) It is shown in the launcher when selecting a game.

For our example game, we will use "Zone 300" as the full name.

## `ap_name`

This is the name that Archipelago will refer to the world by. It should not contain subtitles, but for PWADs it _should_ contain the name of the base game along with the name of the PWAD itself.

For our example game, we're going to use "DOOM II - Zone 300" as the name Archipelago sees.

## `ap_world_name`

This is what the resulting APWorld file will be named after it is generated; do not include the ".apworld" extension. For the sake of quickly determining what the base game for each world is, I like to use the short name of the base game, followed by the short name of the game being worked on; but you can use some other naming scheme if preferred.

For our example game, we'll use a world name of "doom2_zone300"; this means the APWorld that we will generate later will be called "doom2_zone300.apworld".


***


# WAD Files

These two fields tell APDoom and ap_gen_tool where all the game data is.

## `iwad`

This is the IWAD that your game needs to function. For most PWADs, this will be the name of the WAD of the base game; "DOOM.WAD" for Doom 1993, "DOOM2.WAD" for Doom 2, etc. If your game is entirely standalone and does not rely on _any_ other game's assets to function (e.g. HacX, REKKR, Chex Quest), then that game's WAD file _is_ the IWAD, and should be placed here.

Since our example game requires Doom 2, we'll set this to "DOOM2.WAD".

## `required_wads`

This is an array of any additional WAD files (aside from the IWAD) that your game must have in order to run. Ordering is important; APDoom will load WAD files in the order that you specify here. This field is _technically_ optional if the game is entirely standalone and no additional WAD files beyond the already specified IWAD are necessary.

For our example game, we only need to specify the name of Zone 300's own WAD file, "zone300.wad".


***


# Episodes

The last bit of information that we need to generate an APWorld is a list of episodes and their containing levels. To do this, we'll need to lay out our episodes and maps in the `episodes` field.  This field is an array containing Episode objects; inside each of those objects is a `maps` field containing an array of Maps objects, that indicates what maps are available and what their level names are, like so:
```jsonc
"episodes": [
  {
    "maps": [
      {"lump": "E1M1", "name": "Hangar (E1M1)"},
      {"lump": "E1M2", "name": "Nuclear Plant (E1M2)"}
      // ... insert more maps here ...
    ]
  }
  // ... insert more episodes here ...
]
```

In almost all cases, the level name should also include the lump name in parenthesis at the end of it. This not only helps players figure out which level name corresponds to which map slot, but it is also used for a few things like item name groups.

Some games may not have clean "episodes" that you can break up their levels into, like Doom 2. It is still best to separate levels out into smaller episodes regardless, but there is no one "correct" way to do that. A couple of ideas are:
* Split up maps based on intermission screens; Maps 01-11, 12-20, 21-30, and then any secret maps. This is how the Doom 2 world in Archipelago handles episodes.
* Split up maps into 10 level chunks. This mimics how DSDA handles single episode speedruns when no other episode information is provided.
* Split up maps arbitrarily based on what levels feel best to play from a pistol start.

There is realistically no limit to the number of episodes that you can have, nor to the number of maps that can be in one episode. The built-in default level select is only designed to hold about 16 maps, however.


***


# Example Game Json

After filling out all episodes for Zone 300 and adding all of the above fields into a new, empty Json file, this is the result:

```jsonc
{
  "full_name": "Zone 300",
  "short_name": "zone300",
  "ap_name": "DOOM II - Zone 300",
  "ap_world_name": "doom2_zone300",

  "iwad": "DOOM2.WAD",
  "required_wads": ["zone300.wad"],

  "episodes": [
    {  // Episode 1
      "maps": [
        {"lump": "MAP01", "name": "The Spaceport (MAP01)"},
        {"lump": "MAP02", "name": "Control Facility (MAP02)"},
        {"lump": "MAP03", "name": "The Alleyway (MAP03)"},
        {"lump": "MAP04", "name": "Canyon Hub (MAP04)"},
        {"lump": "MAP05", "name": "Skybase 300 (MAP05)"},
        {"lump": "MAP06", "name": "Whispering Corridor (MAP06)"},
        {"lump": "MAP07", "name": "Heavyweight (MAP07)"},
        {"lump": "MAP08", "name": "Waste Disposal Plant (MAP08)"},
        {"lump": "MAP09", "name": "Nuclear Power Station (MAP09)"},
        {"lump": "MAP10", "name": "Cargo Bay (MAP10)"}
      ]
    },
    {  // Episode 2
      "maps": [
        {"lump": "MAP11", "name": "Simbattle (MAP11)"},
        {"lump": "MAP12", "name": "Villa of Pain (MAP12)"},
        {"lump": "MAP13", "name": "Dark Crypt (MAP13)"},
        {"lump": "MAP14", "name": "The Circle (MAP14)"},
        {"lump": "MAP15", "name": "Trouble Town (MAP15)"},
        {"lump": "MAP16", "name": "Bruiser Fortress (MAP16)"},
        {"lump": "MAP17", "name": "Constriction (MAP17)"},
        {"lump": "MAP18", "name": "Zombie Hideout (MAP18)"},
        {"lump": "MAP19", "name": "The Invasion (MAP19)"},
        {"lump": "MAP20", "name": "Death Row (MAP20)"}
      ]
    },
    {  // Episode 3
      "maps": [
        {"lump": "MAP21", "name": "Blood Lust (MAP21)"},
        {"lump": "MAP22", "name": "Firestorm Tomb (MAP22)"},
        {"lump": "MAP23", "name": "Dungeon of Inferno (MAP23)"},
        {"lump": "MAP24", "name": "Cavern of the Evil Spirit (MAP24)"},
        {"lump": "MAP25", "name": "Hellucination (MAP25)"},
        {"lump": "MAP26", "name": "Valley of Brimstone (MAP26)"},
        {"lump": "MAP27", "name": "Dissect (MAP27)"},
        {"lump": "MAP28", "name": "Unholy Demise (MAP28)"},
        {"lump": "MAP29", "name": "Den of Torture (MAP29)"},
        {"lump": "MAP30", "name": "Eternal Core (MAP30)"}
      ]
    },
    {  // Episode 4
      "maps": [
        {"lump": "MAP31", "name": "Creepy (MAP31)"},
        {"lump": "MAP32", "name": "Condemnation (MAP32)"},
        {"lump": "MAP33", "name": "Zerstorung (MAP33)"}
      ]
    }
  ]  // End of Episodes
}
```

Though there are more things that can be added to the Json file later, just this is enough for now to start creating logic within ap_gen_tool.