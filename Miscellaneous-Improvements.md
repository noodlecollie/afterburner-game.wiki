This is a list of improvements to the engine that would be nice to have, but that aren't critical for achieving core objectives.

### Remove hard-coded sounds
Sounds being played upon certain events (eg. the player being hurt) are currently hard-coded into the libraries. These should ideally be scriptable so that the sounds to be played are specified in resource files and can be changed without re-compilation.

### Add event scripting system
According to comments in `hl_events.cpp`, the event `*.sc` files were originally going to be scripts, but the developers ran out of time. It would be nice to have a scripting system of some sort, even if only minimal, to define responses to game events.