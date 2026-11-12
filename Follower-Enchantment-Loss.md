# Warp Crash (MovementMessageWarpToLocation)

## In short
When you trade with a follower, Skyrim strips the enchantments from everything the follower is wearing and never puts them back. The gear stays on, but its effects are gone. Most players notice it on backpacks: the follower's carry weight goes up when you give them the backpack, then drops back to their base value the next time you move an item.

## What is going on
Every time an item moves between you and a living NPC in the container menu, the game runs DispelWornItemEnchantments on that NPC. It marks the enchantment effect of every item they are wearing for removal. The effect still counts until the NPC's next magic update, then it is gone. Nothing casts them again. The game only applies a worn enchantment when an item is equipped, and those items never left the NPC, so they are never equipped again.

Giving a follower armor or a weapon goes one step further. The game rebuilds the follower's whole outfit: it strips every worn enchantment again, forces an actor update that removes those effects on the spot, takes everything off and puts the best gear back on. Putting the gear back on casts its enchantments again, but the new effects only start on the next magic update. Until then the follower has no enchantment effects at all, and the trade menu shows their base carry weight.

Function | 1.5.97 (SE id) | 1.6.1170 and 1.7.104 				(AE id)
-- | -- | --
ContainerMenu::TransferItem 				(hooked) | 50212 | 51141
Actor::DispelWornItemEnchantments | 33828 | 34620
DispelWornItemEnchantsVisitor::Visit | 33851 | 34645
Actor::CastPermanentMagic | 37804 | 38753
Actor::AddObjectToContainer | 36525 | 37525
UpdateWornGear (outfit 				rebuild) | 24234 | 418622
Character::Update (forced 				update, removed) | 37831 | 38785
Equip now: AddWornItem and 				recast | 36976 | 38001
Hook: the call to 				DispelWornItemEnchantments | 50212+0x47B | 51141+0x57D
NOP: the call to 				Character::Update | 24234+0xEE | 418622+0xE6

* 51141 calls 34620 at +0x57D (50212+0x47B), then Update3DModel_Impl (39395, 38404 on 1.5.97). Baked Goods replaces that call with a write_call<5>: it runs the original, then CastPermanentMagic(true, false, false, false) when the actor is not dead.
* 34645 calls DispelEffectsFromItem with force false, so each ActiveEffect is only flagged as dispelled. MagicTarget::UpdateActiveEffects (34527, 33743 on 1.5.97) removes it later.
* For a teammate given armor or a weapon with a process level below 2, 37525+0x36C calls ActorProcess::Update3DModel(0x41) (39907). On 1.5.97, 36525+0x35D goes through 36915. The model update runs UpdateWornGear.
* UpdateWornGear calls 34620 at +0xDB (24234+0xE3), then 38785(actor, 0.0) at +0xE6 (24234+0xEE). 38785 runs UpdateActiveEffects, which removes the dispelled effects at once. It then unequips everything and re-equips through ActorEquipManager::EquipObject (38894, 37938 on 1.5.97) with queueEquip false, at +0x310 and +0x71C (+0x27F and +0x68A on 1.5.97).
* queueEquip false takes the immediate path 38001 (36976 on 1.5.97): AddWornItem, then UpdateArmorAbility (38751) at +0x36D or UpdateWeaponAbility (38752) at +0x2B5 casts the enchantment again (+0x3BB and +0x303 on 1.5.97). The new ActiveEffect starts on the next UpdateActiveEffects, on the Job_Combat_and_magic worker.
* Baked Goods fills the 5-byte call at UpdateWornGear+0xE6 (24234+0xEE) with NOPs. The bytes are e825793000 on 1.6.1170, e825333100 on 1.7.104 and e84de62c00 on 1.5.97. The dispelled effects and the recast ones then swap in the same UpdateActiveEffects pass.

<img src="https://github.com/user-attachments/assets/5fb2159c-735b-4558-a598-d4ace468815a" />
<img src="https://github.com/user-attachments/assets/85a58414-b355-4b1c-afc2-5c2880eaee10" />

