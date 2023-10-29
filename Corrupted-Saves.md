**TL;DR: Do not use mods with community events disabled. If you do, then your save will become corrupted and you will be forced to forever play with community events disabled.**

I had a problem where my save got corrupted. After the game updated from version 1.12.1c to 1.12.2e, my save was corrupted. I back up my saves occasionally, and I found a previous one which was not corrupted.

After some pretty thorough testing (this took several hours due to the process of loading saves, letting the game crash, etc.), I ended up reproducing the corrupted save starting from the backup save.

To reproduce:

1. Take a working save
2. Use the modded .pak
3. Load the save with community events OFF
4. Load the save with community events ON
5. Now, it will crash every time you try to load the save with community events ON, but will work fine with community events OFF.

So basically, if you ever load the save with the mod + community events OFF, it will never allow you to load it again with community events ON. More specifically, you will only be able to load that save with the mod + community events OFF (it will even crash without the mod, regardless of if community events are enabled).

You have a few options for using this mod:
1. Use the mod, disable community events, and accept that you will never be able to play community events on the save. Use a different save to participate in community events and unlock the rewards (the rewards can be redeemed on multiple saves). Trade items between saves with a middle man, if desired.
2. Use the mod, enable community events always.
3. Use the mod, enable community events while using the mod, and disable the mod when you want to disable community events.

The unfortunate reality of this new situation is that using the mod with community events enabled means that parts of the mod will not work (e.g. inventory slot changes). This is the benefit of turning off community events.

- If you want to get the most out of the mod, go with option 1.
- If you want to get the most out of community events, and accept that parts the mod will sometimes not work, go with option 3.
- If you want the lowest risk of a corrupted save (Techland can make things even worse with an update), then go with option 3.

TODO: Verify what happens with the mod and community events toggle when there is no community event currently active.