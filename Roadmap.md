## Features

See also: [Design Ideas](Design-Ideas.md)

### Reading Nightfire MDL files

Support should be added for v14 MDL files. This will involve (at the very least) adding support for weighted blending, and the prospect of implementing this scares me slightly.

### HUD redesign

The HUD should be redesigned from scratch, so that we don't just rely on the Half Life HUD. *TODO: Add planning for this - drawings etc. currently exist in notebook.*

## Bugs

This is a list of current known bugs. It is separate to the GitHub projects page for organising tasks, because I don't want to lump all bugs into one single project (we'd have to manually copy/paste them to a new project every time we wanted to schedule them).

This list is roughly prioritised so that the more critical bugs are listed first.

### Hit detection in multiplayer is iffy

Sometimes shots don't seem to actually register on players when they should have. This is demonstrable when shooting at a `cycler` entity with hitbox drawing on: a shot that should definitely have hit a hitbox sometimes doesn't cause the cycler to advance.

One way of debugging this may be to draw all player hitboxes as persistent wireframe shapes, along with the bullet trace, when a shot happens. The position of the hitboxes on the server at that point in time would then be made obvious.

### Fullscreen doesn't seem to work properly on high DPI screens

### Dead bodies pause animating until the player respawns
