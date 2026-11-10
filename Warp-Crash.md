# Warp Crash (MovementMessageWarpToLocation)

## In short
Skyrim can crash when it tries to move an NPC or creature that was just deleted or disabled. This usually happens with mods like random start and encounter mods that disable an actor through an enable parent and later turn it back on.

## Is this your crash?
<img src="https://github.com/user-attachments/assets/345fb0ea-5537-493e-9b0f-e20552eb6c57" />
<p align="center">
  <code>EXCEPTION_ACCESS_VIOLATION at SkyrimSE.exe+070F410, instruction mov rax, [rcx+0x08]</code><br>
</p>

## What is going on
When the game moves an actor to a new location, whether it's being re-enabled or repositioned by a script from mods like ([Extended Encounters](https://www.nexusmods.com/skyrimspecialedition/mods/44810) & [Adventurer's Start](https://www.nexusmods.com/skyrimspecialedition/mods/145599) (NO FAULT OF THESE AMAZING MODS)), it adds a warp message to that actor's movement queue. A worker thread processes the queue shortly afterward.

Before it moves the actor, the warp handler asks the actor's AI process what the actor is doing. If the actor was deleted or disabled in between, its AI process is already gone. The handler never checks for that, uses the missing process anyway, and the game crashes.

The game does check whether the actor is disabled or deleted, but only after it has handled a message, not before.

## When it happens and why it happens?
* Random start and encounter mods that disable actors through an enable parent, then turn the parent back on when the encounter ends.
* Scripts that delete or disable an actor right after moving it.
* Quests that clean up their actors in the same moment they move them.

## Appendix:

Function | 1.5.97 (SE id) | 1.6.1170 and 1.7.104 				(AE id)
-- | -- | --
Crash: reads process+0x8, 				process never null-checked | 38818 | 39848
Warp message handler | 36853 | 37877
Handler reads 				currentProcess, calls the crash function | 36853+0x26, 				+0x2D | 37877+0x26, 				+0x2D
MessageHandlerWrapper<MovementMessageWarpToLocation> 				vtable | 260653 | 207609
Hook: vfunc 1 of that 				vtable | 37182 | 38181
Message dispatch | not mapped | 37892
MovementControllerNPC 				message loop | not mapped | 41717

* currentProcess is at Actor+0xF0 on 1.5.97 and Actor+0xF8 on 1.6.1170 and 1.7.104. The handler loads it and passes it straight to 39848, which only null-checks the pointer one level down.
* 41717 stops processing an actor's messages once formFlags & 0x820 (kDisabled or kDeleted) is set, but it checks after dispatching each message, so the first message for a removed actor still runs.
* vfunc 1 of the wrapper is a five-instruction forwarder: (wrapper, actor, message) to the handler. Baked Goods replaces that slot with write_vfunc (no trampoline) through CommonLibSSE-NG's RE::VTABLE_ActorMovementMessageMap_16___MessageHandlerWrapper_MovementMessageWarpToLocation_. The thunk returns 1 when the actor has no currentProcess and calls the original otherwise. 1 is what the handler itself always returns.

<img src="https://github.com/user-attachments/assets/4c560623-7d87-4b8c-97fe-c80d1bccce0d" />