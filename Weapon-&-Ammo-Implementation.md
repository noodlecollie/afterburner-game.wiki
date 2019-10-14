This is a reference for all areas of the original Half Life code that deal with weapon/ammo management and functionality. Hopefully we can cut down the scope of this so that creating new weapons is easier.

## Server

* Individual weapon files, eg. `glock.cpp`. This is where the actual functionality of the weapon lives.
* `weapons.h`: Definitions of all weapons and base weapon classes.
* `weapons.cpp`: Catch-all for common weapon-related implementation. Includes implementation of some `CBasePlayerWeapon`/`CBasePlayerItem` functions, and also things like ejecting shells and drawing blood. Contains important statements for precaching weapons on world load (`W_Precache()`).

## Client

* `hl/hl_weapons.cpp`: Weapon prediction.
* `hl/hl_events.cpp`: Binding to weapon event handling.
* `ev_hldm.cpp`: Implementation of weapon event handlers. Responsible for client-visible effects such as tracers and bullet marks.
* `ammo.h`: Misleadingly titled. Contains the `WEAPON` struct definition used by `WeaponResource`, as well as definitions relating to weapon HUD sprites.
* `ammo.cpp`: Implementation for `WeaponResource` and `CHudAmmo`. Manages sprites for weapons, drawing ammo count, handling user commands, etc.

## Common

* `weaponinfo.h`: Contains the `weapon_data_t` struct used in weapon prediction.