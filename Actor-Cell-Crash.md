# Actor Cell Crash (QueuedCharacter / "BSFadeNode")

## In short
Skyrim can crash when an NPC or creature finishes loading its model just as it walks into a new cell. The crash log usually lists a BSFadeNode, which makes it look like a broken mesh, but it is not a mesh problem. Baked Goods fixes it with the bQueued3DCellFix option, which is on by default.

1. Is this your crash?
<img width="1168" height="491" alt="image" src="https://github.com/user-attachments/assets/2c9f0d82-55ab-4017-b0bf-f8f671d3967e" />
