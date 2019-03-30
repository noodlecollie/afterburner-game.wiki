# Completed Features

## Nightfire Texture Loading

PNGs can be loaded from the `textures` directory on disk and used in-game.

## BSP Format Tweaks

Because Nightfire BSPs are structured fundamentally differently from Half-Life BSPs, the easiest way to import Nightfire maps into the engine is to decompile and recompile them as Half-Life BSPs with minor changes to the BSP format.

I'll warn you right now - the ZHLT codebase is one of the worst things I've ever had to work with, and gives me a headache to attempt to find anything within it. The minimal amount of work has been done to modify the BSP format so that it supports Nightfire features. These modifications include:

* Changing the BSP version.
* Writing texture paths as strings into the textures lump, in addition to miptex. Miptex are still kept in the lump because lightmaps can be written as miptex textures if certain compile options are set, and it could be useful to allow texture embedding into the BSP moving forward.
* Some refactoring to the surrounding code to add proper definitions for "special" textures, and an actual class for holding textures instead of a raw byte array (how did anyone get anything done using that??).

Note that at time of writing, there is no differentiation between normal, player, NPC and enemy clips - they are all treated as normal clips. This needs to be fixed in future.

# Pending Features

## Nightfire MDL Loading

The Nightfire MDL files have a different structure to standard Half-Life MDL files. Some research salvaged from the internet can be found in the `docs` folder in the repo. Nightfire MDL compiler code samples can also be found at https://github.com/x6herbius/nightfire-model-compiler (thanks go to UltimateSniper and Ford).

# Abandoned Features

## Nightfire BSP loading

It turned out that there were some major roadblocks to loading Nightfire BSPs into the engine directly. [This page](Nightfire-BSP-Import-Process) documents the details. Instead, it was decided that the Nightfire BSPs would be better dealt with by recompiling to a tweaked BSP format (as above).

# Useful Resources

* [Compile tools repo](https://github.com/x6herbius/afterburner-compiletools/wiki)
