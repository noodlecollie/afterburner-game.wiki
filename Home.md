Afterburner Engine
==================

# Completed Features

## Nightfire Texture Loading

PNGs can be loaded from the `textures` directory on disk and used in-game.

# Pending Features

## BSP Format Tweaks

Because Nightfire BSPs are structured fundamentally differently from Half-Life BSPs, the easiest way to import Nightfire maps into the engine is to decompile and recompile them as Half-Life BSPs with minor changes to the BSP format. The texture path must be lengthened to at least 64 characters, to allow Nightfire textures to be loaded from disk.

`vrad` will also need to be updated to support importing PNG textures from disk, so that they can be used for reflected light calculations.

## Nightfire MDL Loading

The Nightfire MDL files have a different structure to standard Half-Life MDL files. Some research salvaged from the internet can be found in the `docs` folder in the repo. Nightfire MDL compiler code samples can also be found at https://github.com/x6herbius/nightfire-model-compiler.

# Obsolete Development

The following pages refer to development which is no longer in progress.

* [Translating Nightfire BSPs](Nightfire-BSP-Import-Process)

# Useful Documentation

* [Nightfire BSP Format](Nightfire-BSP-Format)
* [JBN Decompiler](JBN-Decompiler)
* [JBN Decompiler Compatibility for Existing Nightfire Maps](JBN-Decompiler-Compatibility)
