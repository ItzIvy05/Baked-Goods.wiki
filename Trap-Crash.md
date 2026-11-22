# Warp Crash (MovementMessageWarpToLocation)

Skyrim can crash when a trap's collision is removed while the game still remembers someone standing in it. Baked Goods fixes it with the bTrapListenerFix option, which is on by default.

## What is going on
When an actor touches a trap, the game remembers the trap's collision and the actor. It keeps going through that list to hit whoever is still inside.

Trap collision comes in two kinds: solid bodies, and phantoms, which are areas that only detect contact. When a solid body is removed, the game forgets its trap entry. When a phantom is removed, the game only clears its trigger list and leaves the trap entry behind. The entry then points at collision that can already be freed, and the next pass reads it.

## When it happens and why it happens?
* Traps and gas clouds that use a phantom and are removed while an actor is still inside.
* Scripts that disable or delete a trap right after it hits something.

## Appendix:

Function | 1.5.97 (SE id) | 1.6.1170 and 1.7.104 				(AE id)
-- | -- | --
Crash: TrapTargetEntry 				update reads the collidable | 25492+0x5F | 26032+0x60
TrapEntry update | 25491 | 26031
Trap list update | 25513 | 26053
Contact feed, layers 14 				and 16 | 78557, 				78558 | 80512, 				80510
Contact added | 25523 | 26067
Entity removed, clears the 				trap entry | 25518 | 26062
RemoveTrapEntry | 25190 | 25718
TESTrapListener phantom 				vtable | 242768 | 196408
Hook: vfunc 2 of that 				vtable, phantom removed | 25521 | 26065

* Trap entries are at listener+0x8 and trigger entries at listener+0x30. The phantom listener is at listener+0x28.
* A trap entry keeps its next entry at +0x10 and its collidable at +0x18.
* 78557 / 80512 and 78558 / 80510 pass on contacts with a collidable on layer 14 (kTrap) or 16 (kCloudTrap) and never check whether it is a body or a phantom.
* 25521 / 26065 only walks the list at listener+0x30. 25518 / 26062 is the entity callback, and it is the one that calls RemoveTrapEntry.

<img src="https://github.com/user-attachments/assets/40973bf0-abd7-4a02-aeed-64219cafda90" />
<img src="https://github.com/user-attachments/assets/97ace255-726b-4d24-8b69-fdf5af7b2afa" />

