# Keyboard Crash (BSWin32KeyboardDevice)

## In short
Skyrim can crash while it reads the keyboard. It happens most often right after the game window loses focus: alt-tab, the Steam overlay, a notification popping up, or during a loading screen. Baked Goods fixes it with the bKeyboardDataFix option, which is on by default.

## Is this your crash?
<img src="https://github.com/user-attachments/assets/c83578eb-4afb-42d7-add4-d3a7f6d2cdf2" width="100%" />

## What is going on
Every frame, Skyrim asks Windows (DirectInput) for up to 10 new key presses and releases. It keeps them in a small 10-slot buffer.
The bug: the game never checks whether Windows actually answered. If the keyboard was not available at that moment, for example because the window had just lost focus, Windows answers with nothing, but the game still goes through all 10 slots. Slots that were never filled hold leftover junk from memory. The game uses that junk as a key number, the number is far outside the 256 key table, and the game crashes.

## What is going on
NPC and creature models load in the background. When a model is ready, the game attaches it to the cell the actor is standing in.
To do that, the game reads the actor's cell twice: once to check that the cell is ready, and again a moment later to attach the model. The actor's cell is updated by other threads without any lock. If the actor crosses into a new cell in that tiny gap, the second read lands in the moment where the actor is between cells and its cell is empty. The game then tries to attach the model to "no cell" and crashes.
The game already knows the cell can be empty here: it checks for that right after the attach. It just does not check before.

## When it happens and what makes it more likely
* Alt-tab, or clicking another window or monitor.
* Loading screens, where the keyboard is read on a different thread.
* The Steam overlay (Shift+Tab, or Steam notifications). It hooks the same keyboard reads the game uses.
* Media Keys Fix. It switches the keyboard to non-exclusive mode so media keys work. That is fine on its own, but the keyboard then drops out every time the window loses focus, so failed reads happen much more often.

None of these mods are broken. They only make the game's own missing check matter more often.

## How Baked Goods fixes it
Before each keyboard read, Baked Goods marks all 10 slots as empty. After Windows answers, the game only gets the slots Windows actually filled, and only key numbers that fit its 256-key table.

Rever Engineering (My nemesis and a new addiction I found with the help of the RE Discord and Fellix.
Function | 1.5.97 (SE id) | 1.6.1170 and 1.7.104 				(AE id)
-- | -- | --
BSWin32KeyboardDevice::Process | 67472 | 68782
BSDirectInputManager::GetDeviceData | 67376 | 68678
Hook: the call to 				GetDeviceData | 67472+0xA1 | 68782+0xA1
Crash: curState[ofs] 				with no range check | 67472+0xF2 | 68782+0xF2

Baked Goods hooks the call at +0xA1 with a write_call<5>. The thunk fills the slots with an empty marker, calls the original, then cuts the count at the first slot that is still empty or out of range. The Ghidra screenshots for all three runtimes are in the same folder as this guide.
<img src="https://github.com/user-attachments/assets/89f6b856-67e9-463d-a49d-a2832bdad1c3" width="100%" />
<img src="https://github.com/user-attachments/assets/49b78704-19da-4276-a1c5-2146c16b08e3" width="100%" />

