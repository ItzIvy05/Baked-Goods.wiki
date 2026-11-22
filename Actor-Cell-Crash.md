# Actor Cell Crash (QueuedCharacter / "BSFadeNode")

## In short
Skyrim can crash when an NPC or creature finishes loading its model just as it walks into a new cell. The crash log usually lists a BSFadeNode, which makes it look like a broken mesh, but it is not a mesh problem. Baked Goods fixes it with the bQueued3DCellFix option, which is on by default.

## Is this your crash?
<img src="https://github.com/user-attachments/assets/2c9f0d82-55ab-4017-b0bf-f8f671d3967e" width="100%" />


## Red herrings in this log
* The BSFadeNode "skeleton.nif" is the actor's own model that just finished loading. It is fine. Don't hunt for a broken skeleton. This is a false alarm.
* Other BSFadeNodes (effects, waterfalls, anything else) in the call stack are leftovers from earlier work on the same thread.
* The actor itself (the bear in the example) is just the one that happened to be loading. Any NPC or creature can hit this.

## What is going on
NPC and creature models load in the background. When a model is ready, the game attaches it to the cell the actor is standing in.

To do that, the game reads the actor's cell twice: once to check that the cell is ready, and again a moment later to attach the model. The actor's cell is updated by other threads without any lock. If the actor crosses into a new cell in that tiny gap, the second read lands in the moment where the actor is between cells and its cell is empty. The game then tries to attach the model to "no cell" and crashes.

The game already knows the cell can be empty here: it checks for that right after the attach. It just does not check before.

Crash 2 happens a step later in the same attach. If the actor has no model attached at that point, the game queues it to load again and counts it in its cell. That is one more read of the actor's cell. If the actor has crossed into a cell that is not loaded, there is nothing to count in, and the game crashes. In both logs this was found in, the cell that was checked and the cell that crashed were two different cells.

The game knows this one too: it checks for a missing cell when it counts back down. It just does not check when it counts up.

## When it happens and what makes it more likely
* Actors walking or running across cell borders while their model is still loading: wildlife, patrols, followers catching up, horses.
* Arriving in a busy outdoor area (fast travel, riding fast), where many actors load at once.
* Anything that makes models take longer to load, like very heavy meshes and textures or a slow disk, widens the gap.

It is a timing problem, so it is rare and cannot be reproduced on demand. Two crashes in the same place do not mean a specific mod or creature is broken.

## How Baked Goods fixes it
Right before the model is attached, Baked Goods asks the game's own "is this cell ready?" question again, about the cell that is actually going to be used. If the answer is no, the attach is skipped, which is exactly what the game already does when its first check says no.

What it does not fix
* BSFadeNode crashes with a different top line. Real broken meshes crash in other places, usually while the mesh is being loaded or drawn.
* Crashes where the call stack does not go through 
  1. AE: 18978 / 13355 / 13023
  2. SE: 18520 / 13209 / 12880 


## Reverse Engineering (My nemesis and a new addiction I found with the help of the RE Discord and Fellix.)
Baked Goods hooks the call at +0x179 / +0x1AB with a write_call<5> and runs the gate (13163 / 13308) on the cell that is actually passed. 
QueuedReference, QueuedActor, QueuedCharacter, QueuedPlayer and QueuedTree loads all go through this one function. 
<img src="https://github.com/user-attachments/assets/e2d42e28-cd18-4608-ae34-451b9c983c37" width="100%" />
<img src="https://github.com/user-attachments/assets/abb47542-a145-468c-b227-b29ce57f6553" width="100%" />

The engine path, with ids from the Address Library:</p>

Function | 1.5.97 (SE id) | 1.6.1170 and 1.7.104 				(AE id)
-- | -- | --
Queued reference attach 3D 				(hooked) | 12880 | 13023
TES::sub, attaches the 3D 				to the cell | 13209 | 13355
Cell attach gate (is the 				cell ready?) | 13163 | 13308
Cell 3D builder (crash 1) | 18520 | 18978
Hook: the call to TES::sub | 12880+0x179 | 13023+0x1AB
Queue reference load 				(hooked) | 12910 | 13057
Queued from the attach | 19315+0x168 | 19742+0x168
queuedRefCount++ (crash 2) | 18672 | 19151
criticalQueuedRefCount++ | 18675 | 19155
queuedDistantRefCount++ | 18677 | 19159
queuedRefCount--, checks 				loadedData | 18673 | 19152
Hook: queuedRefCount++ | 12910+0x3AD | 13057+0x347
Hook: 				criticalQueuedRefCount++ | 12910+0x3C2 | 13057+0x35C
Hook: 				queuedDistantRefCount++ | 12910+0x3DA | 13057+0x374