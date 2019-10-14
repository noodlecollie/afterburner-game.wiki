**Task:** https://github.com/x6herbius/afterburner-game/projects/1#card-11981404

## Weapon

`CGenericWeapon` - weapon class driven by static attributes. By default:

* Primary fire using clip 0
* No secondary fire or clip 1
* Fire cycle rate 0.3
* Accuracy cone 0.01
* Semi-automatic
* Uses auto-aim
* 1 bullet per shot
* 8 bullets per clip
* 8 bullets when picked up
* Normal volume and muzzle flash brightness
* Pref weight of 1
* First global ID (0? 1?)
* No flags
* Uses P99 weapon models and animations, one-handed
* Weapon slot 0, position 0
* One idle animation

Default generic ammo has:

* Max 32 rounds

## Ammo

Ammo is currently all over the place. We need a system of defining attributes for ammo in the same way as weapons.

Common attributes across ammo types:
* Name
* Max carry
* Current count
* Base damage per shot (this will need to be modified by skill level)

### Notes

The general rule seems to be that ammo is referred to by string name. Things that actually need an integer index can map a name to an index (eg. netcode/prediction).

* `CBaseEntity` currently stores ammo counts for each type as individual integers (`cbase.h:341`). Eww. Can we improve this?
    * EDIT: Yes, we can. These variables don't seem to actually be used, so they can be deleted.
* `clientdata_t` (`entity_state.h`) stores ammo data for prediction purposes - again, as individual integers. This should at least be made into an array.
    * EDIT: These can also be deleted.
* `CBasePlayer` holds `m_rgAmmo[]` and `m_rgAmmoLast[]` (`player.h:185`). These are used in saved data, which is fair enough. `m_rgAmmo[]` seems to hold the live values, and `m_rgAmmoLast[]` is only used to determine whether ammo has changed (and so to send a message about it).
    * `CBasePlayer::GetAmmoIndex()` returns an ammo index for a given ammo string.
    * `CBasePlayer::AmmoInventory()` returns how much ammo the player holds for a given ammo index.

Damage for bullets is currently applied according to the bullet type. In our case we really want damage per weapon  (ie. per ammo) type, so probably best to override this. Perhaps create a generic bullet type? Then if a round is fired with this generic bullet type, the game should look up the damage value for the ammo that was used.