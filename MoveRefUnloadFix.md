# MoveRefUnloadFix
Engine bug: an infinite loading screen when an NPC is moved into an unloaded cell while its 3D is still loading. Fixed in Baked Goods (bMoveRefUnloadFix).

# Symptom
Walking through a load door hangs forever on the loading screen.

A Crash Logger thread dump of the hang shows two threads waiting on each other:
* Main thread: grid change (13316) blocked on a mutex (13129), waiting for the NPC's queued 3D load to finish.
* IO loader thread 191: inside that very 3D load, running Havok sync 19826 → MoveRefToNewSpace 19799 → Set3D wrapper 12358 → Actor::Set3D → 19729 → 13058 → 13090 → IOManager wait 75637. It is waiting on its own queued task, which can never finish because it is the thread that would finish it.

# Cause
TESObjectREFR::MoveRefToNewSpace (SE 19372 / AE 19799) moves a reference to a new cell. When the destination cell is not loaded, it unloads the reference's 3D immediately by calling the Set3D(nullptr) wrapper (SE 12233 / AE 12358)

Fix
Baked Goods replaces the call in Figure 1. On the main thread it runs the original call unchanged. On any other thread it queues task 0x18, the same task the engine uses in Figure 3, so the unload happens on the main thread where it cannot wait on itself.

The task pool is drained every frame from Main::Update (36564 → 36891), so the unload still happens, one frame later and on the right thread. This removes the deadlock itself. It does not skip, suppress or time out anything.

## Code
```
struct Unload3D {
    static void thunk(RE::TESObjectREFR* a_ref, RE::NiAVObject* a_3D, bool a_queue) {
        if (RE::Main::GetSingleton()->GetMainRuntimeData().threadID != GetCurrentThreadId()) {
            QueueUnload3D(RE::TaskQueueInterface::GetSingleton(), a_ref);
            return;
        }
        func(a_ref, a_3D, a_queue);
    }
    static inline REL::Relocation<decltype(thunk)> func;
};

REL::Relocation<std::uintptr_t> target{RELOCATION_ID(19372, 19799), REL::VariantOffset(0x1E6, 0x1D8, 0x0)};
Unload3D::func = target.write_call<5>(Unload3D::thunk);
```
One thread-id compare and one call. No loop, no extra thread, no per-frame work.

# Addresses
  | 1.5.97 | 1.6.1170 / 1.7.104
-- | -- | --
MoveRefToNewSpace | 19372 			+0x1E6 | 19799 			+0x1D8
Hook bytes | e8 			e5 bd e9 ff | e8 			43 ec e8 ff / e8 a3 dc e8 ff
Set3D wrapper | 12233 | 12358
Queue task 0x18 | 35968 | 36943
HandleTask | 36016 | 36991
ShouldUseTaskQueue | 38079 | 39033