# Actor Cell Crash (QueuedCharacter / "BSFadeNode")

## In short
Skyrim can crash when an NPC or creature finishes loading its model at the same moment it walks into a new cell. Cells are the square pieces the world is cut into. The crash log usually lists a BSFadeNode, which makes it look like a broken mesh, but it is not a mesh problem. Baked Goods fixes it with the bQueued3DCellFix option, which is on by default.