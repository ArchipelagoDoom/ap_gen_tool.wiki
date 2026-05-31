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

The last bit of information that we need to generate an APWorld is a list of episodes and their containing levels.

TODO


***


# Example World

```jsonc
{
  "full_name": "Zone 300",
  "short_name": "zone300",
  "ap_name": "DOOM II - Zone 300",
  "ap_world_name": "doom2_zone300",
  "iwad": "DOOM2.WAD",
  "required_wads": "zone300.wad",

  "episodes": [
    // Episode 1
    {
      "maps": [
        {"lump": "MAP01", "name": "The Spaceport"},
        {"lump": "MAP02", "name": "Control Facility"},
        {"lump": "MAP03", "name": "The Alleyway"},
        {"lump": "MAP04", "name": "Canyon Hub"},
        {"lump": "MAP05", "name": "Skybase 300"},
        {"lump": "MAP06", "name": "Whispering Corridor"},
        {"lump": "MAP07", "name": "Heavyweight"},
        {"lump": "MAP08", "name": "Waste Disposal Plant"},
        {"lump": "MAP09", "name": "Nuclear Power Station"},
        {"lump": "MAP10", "name": "Cargo Bay"}
      ]
    },

    // Episode 2
    {
      "maps": [
        {"lump": "MAP11", "name": "Simbattle"},
        {"lump": "MAP12", "name": "Villa of Pain"},
        {"lump": "MAP13", "name": "Dark Crypt"},
        {"lump": "MAP14", "name": "The Circle"},
        {"lump": "MAP15", "name": "Trouble Town"},
        {"lump": "MAP16", "name": "Bruiser Fortress"},
        {"lump": "MAP17", "name": "Constriction"},
        {"lump": "MAP18", "name": "Zombie Hideout"},
        {"lump": "MAP19", "name": "The Invasion"},
        {"lump": "MAP20", "name": "Death Row"}
      ]
    },

    // Episode 3
    {
      "maps": [
        {"lump": "MAP21", "name": "Blood Lust"},
        {"lump": "MAP22", "name": "Firestorm Tomb"},
        {"lump": "MAP23", "name": "Dungeon of Inferno"},
        {"lump": "MAP24", "name": "Cavern of the Evil Spirit"},
        {"lump": "MAP25", "name": "Hellucination"},
        {"lump": "MAP26", "name": "Valley of Brimstone"},
        {"lump": "MAP27", "name": "Dissect"},
        {"lump": "MAP28", "name": "Unholy Demise"},
        {"lump": "MAP29", "name": "Den of Torture"},
        {"lump": "MAP30", "name": "Eternal Core"}
      ]
    },

    // Episode 4 (Secret Levels)
    {
      "name": "Secret Levels",
      "minor": true,  // Secret levels can't be played on their own
      "default": false,  // Secret levels aren't enabled by default
      "maps": [
        {"lump": "MAP31", "name": "Creepy"},
        {"lump": "MAP32", "name": "Condemnation"},
        {"lump": "MAP33", "name": "Zerstorung"}
      ]
    }
  ]  // End of Episodes
}
```
