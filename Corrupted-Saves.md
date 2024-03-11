### Update 3/11/2024

If your save is unable to be played regardless of the presence of mods and regardless of if community events are enabled/disabled, you can launch the game in Offline mode ("Go Offline" on Steam) and it will allow you to load the game. This just happened to mine.

Mods are extremely flakey with the current way events are implemented, so your save may be unusable during a certain event or after any random game update. Eventually it may work again, but in the meantime, you will have to use another save to complete event challenges / play with friends, or play in offline mode.

### Update 12/28/2023

**TL;DR: Your saves may become corrupted/uncorrupted after any game update when using a mod. An update can allow you to load saves that would previously crash, but it can also cause you to crash when loading saves that were previously fine.**

After an update in November or December for the game, my previously-corrupted save was working again under some circumstances. Previously, the game would crash when loading the save with the mod + community events on, or without the mod (regardless of community events toggle). So in four possible configurations (mod on/off, events on/off), I was only able to run the game with one of them: mod on, events off. After that update, I'm now able to run the save with two configurations: mod on, events on/off. But I'm required to use the mod to prevent crashing. The downside of this update is that now, even for a fresh, uncorrupted save, the game crashes unless I run the save with mods. Previously, on that fresh save, I was able to run the game with the following configurations:

- mods on, events on
- mods off, events on
- mods off, events off

Previously, if I were to do mods on, events off, the game would load, but it would corrupt the save. Any other configuration was fine. But now, I can't even run the save with mods off at all.

So things will change with updates. It's possible that they will fix all of this in a future update, or fix nothing, or make it worse, or fix some things and break others.

The previous TL;DR was that if you ever use the mod with events disabled, then it would corrupt your save. Now, the TL;DR is that if you ever load the save with the mod, you cannot load it without the mod again. Who knows if that will be fixed in a future update?

I tried to test which lines of the mod cause the game to crash, but it's not purely dependent on the contents of the mod. For example, I reverted line X of the mod back to line X of the original game file, and the game loaded fine. Then I reverted line Y, and the game crashed. After reverting line Y again (back to modded value), the game still crashes, despite the content of the mod being identical to when it would load the game fine. Because of this impurity in my tests, I stopped partway through. This is the table I was coming up with, but I noticed this testing impurity twice, so even this table could be wrong depending on additional context with your save. But at least you can use this mod and then later disable the weapon durability and infinite arrow changes.

| Property    | Can Be Reverted? |
|---|---|
| MeleeWpnDurabilityMulReduce | Y |
| InfiniteArrows | Y |
| ThrownMeleeWeaponDurabilityLoss | Y |
| EquipmentSlotsCount | N? |
| ConsumableSlotsCount | Y? |
| QuickSlotsCount | Y |
| MaxInventorySize | Y |
| AmmoSlotsCount | Y |
| StorageAmmoSlotsCount | Y |

### First revision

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