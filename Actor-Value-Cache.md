# Actor Value Cache (ActorValueStorage)

## In short
Skyrim can crash while it updates the magic effects on an NPC or creature. It happens when the game resets that same actor at the same moment: a script calls Reset() on it, a quest resets its aliases, or the console command resetref(mostly mod authors) is used. It is a timing bug in the game itself. It is rare, and it is usually a rare bug almost impossible to reproduce because of the nature of the bug.

## Is this your crash?
<img src="https://github.com/user-attachments/assets/4896bbfb-7871-4b92-aa66-c1cc31fc4da4" />
<p align="center">
  <code>EXCEPTION_ACCESS_VIOLATION at SkyrimSE.exe+06D05DD, instruction movss [rax+rbx*4], xmm6</code><br>
  <code>The crashing thread is a worker thread (BSJobs::JobThread) that updates actors' combat and magic, not the main thread. That is normal for this crash.</code>
</p>

