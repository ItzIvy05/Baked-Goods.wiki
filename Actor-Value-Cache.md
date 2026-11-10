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