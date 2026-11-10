# Actor Value Cache (ActorValueStorage)

## In short
Skyrim can crash while it updates the magic effects on an NPC or creature. It happens when the game resets that same actor at the same moment: a script calls Reset() on it, a quest resets its aliases, or the console command resetref(mostly mod authors) is used. It is a timing bug in the game itself. It is rare, and it is usually a rare bug almost impossible to reproduce because of the nature of the bug.

## Is this your crash?
<img src="https://github.com/user-attachments/assets/4896bbfb-7871-4b92-aa66-c1cc31fc4da4" />
<p align="center">
  <code>EXCEPTION_ACCESS_VIOLATION at SkyrimSE.exe+06D05DD, instruction movss [rax+rbx*4], xmm6</code><br>
  <code>The crashing thread is a worker thread (BSJobs::JobThread) that updates actors' combat and magic, not the main thread. That is normal for this crash.</code>
</p>

## What is going on
Every NPC and creature keeps a small cache of its base actor values: health, magicka, stamina, skills and so on. The cache is two lists side by side. One says which actor values are in the cache, the other holds the numbers.

When the game resets an actor, it empties that cache in two steps. First it frees the list of numbers. Then it clears the list of which values are cached. The first step is protected by a lock. The second step happens after the lock has already been released.

Magic effects are updated on a separate worker thread. If that thread needs one of the actor's base values in the short gap between those two steps, it finds no numbers, works the value out again and tries to store it. The other list still says that value is cached, so the game writes the new number straight into the list of numbers, which no longer exists. That write crashes the game.

## When it happens and why it happens?
* Scripts that call Reset() on an NPC or creature that is loaded nearby, for example respawn or cleanup scripts.
* Quests starting or stopping, when their aliases reset the actors they hold.
* Dead actors respawning when their cell resets.
* Actors with magic effects that read their actor values all the time, for example abilities that change health, magicka or stamina. They ask more often, so they are more likely to land in the gap.

## Appendix
The engine path, with ids from the Address Library:
Function | 1.5.97 (SE id) | 1.6.1170 and 1.7.104 				(AE id)
-- | -- | --
Base-value cache: set 				(crash) | 38062 | 39017
Base-value cache: clear | 38064 | 39019
Base-value cache: read | 38061 | 39016
ActorValueOwner::GetBaseActorValue 				(Actor) | 37519 | 38464
Invalidate cached values | 37529 | 38478
Actor reinit | 14256 | 14374
Actor reset | 36333 | 37323
Crash: found path writes 				entries[idx] | 38062+0x241 | 39017+0x25D
Clear: entries = nullptr 				under the lock | 38064+0x95 | 39019+0x8E
Clear: unlock, then key 				string reset | 38064+0xA0, 				+0xB0 | 39019+0x9D, 				+0xAD

* avStorage.baseValues is a LocalMap<float>: a BSFixedString of keys (actor value + 1) and a float* entries array (CommonLibSSE-NG RE::ActorValueStorage, Actor.h). It sits at Actor+0x200 on 1.5.97 and Actor+0x208 on 1.6.1170 and 1.7.104.
* 39019 frees entries and stores nullptr while it holds the global avStorage lock, releases the lock, and only then assigns an empty string to the keys.
* 39016 returns false when entries is null, even if the key is listed, so 38464 recomputes the base value and calls 39017 to cache it.
* 39017 takes the same lock, finds the stale key and writes entries[idx] with no null check. With entries null the write goes to idx * 4. In the reported log idx was 3, so the write hit 0xC.
* 38478 calls 39019 only when its second argument is true. 14374 passes true at +0x339 (14256+0x261 on 1.5.97). 37323 (36333 on 1.5.97) calls 14374 at +0x98. Its callers include Papyrus ObjectReference.Reset (SkyrimScript::ResetFunctor), the console resetref handler, and BGSRefAlias and TESQuest resets. The cell respawn path (37292, 36302 on 1.5.97) also calls 38478 with true.
* The crash runs on the Job_Combat_and_magic worker (39065 on 1.6.1170): MagicTarget::UpdateActiveEffects (34527), ActiveEffect::Update (34092), ValueModifierEffect (35086), then 38464 and 39017.

<img src="https://github.com/user-attachments/assets/a66ad750-32f9-498a-9b3a-7f27d5e3de89" />
<img src="https://github.com/user-attachments/assets/d9bd70b3-a2c9-4f6e-9925-76afaa2e7f75" />
