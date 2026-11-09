# Keyboard Crash (BSWin32KeyboardDevice)

## In short
Skyrim can crash while it updates the magic effects on an NPC or creature. It happens when the game resets that same actor at the same moment: a script calls Reset() on it, a quest resets its aliases, or the console command resetref(mostly mod authors) is used. It is a timing bug in the game itself. It is rare, and it is usually a rare bug almost impossible to reproduce because of the nature of the bug.

## Is this your crash?

