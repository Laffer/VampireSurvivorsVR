# Vampire Survivors VR

![Vampire Survivors VR](promo.png)

A VR mod for **Vampire Survivors** on Steam, with a test version for [Pico 4 and Quest](#on-a-pico-4-or-quest-without-a-pc-test-version). The battlefield becomes a table in front of you: the ground lies down, and every character, monster and pickup stands up on it in real 3D. Or step inside in first person, or follow your character in third person. Made by Laffer.

*The picture above is promo art, not a screenshot.*

## You need
- Windows 10/11 and the Steam version of Vampire Survivors (made on 1.17.127)
- A PC VR headset and SteamVR, or another OpenXR runtime
- VR controllers, a gamepad, or keyboard and mouse
- [Microsoft Visual C++ runtime (x64)](https://aka.ms/vs/17/release/vc_redist.x64.exe). Most PCs have it, and the launcher tells you if it is missing
- Optional: bHaptics gear, with the bHaptics Player running

## Install (PC)
1. Download `VampireSurvivorsVR-1.0.3.zip` from the [latest release](https://github.com/Laffer/VampireSurvivorsVR/releases/latest) and unzip it anywhere.
2. Close the game, run **VampireSurvivorsVR.exe** and press **INSTALL**.
3. Start SteamVR, put the headset on and press **START**. You can also start the game normally from Steam.

The exe is not signed, so Windows may show "Windows protected your PC". Choose **More info**, then **Run anyway**, if you downloaded it from this page.

**Update:** run the new version's exe and press **UPDATE**. Your settings are kept. From v1.0.3 on the launcher finds new versions by itself: press **UPDATE TO ...** and it does the rest. To look, it asks GitHub at each start; you can switch that off.
**Remove:** press **UNINSTALL** in the same exe. The game's own files are not changed.

## On a Pico 4 or Quest, without a PC (test version)
There is a test version that runs on the headset itself: **Vampire Survivors VR Mod for Pico 4 and Quest**, on the [Releases](https://github.com/Laffer/VampireSurvivorsVR/releases) page, marked *Pre-release*.

It is based on the **Android** game, not the Steam one. The download contains no game files: the installer copies the game from your own Android phone, adds VR to the copy, and puts it on the headset. Nothing on the phone is changed.

You need a Pico 4 or a Quest (2, Pro, 3 or 3S), an Android phone with Vampire Survivors from Google Play, a Windows PC and a USB cable.
1. Download the newest `Pico4` zip (it is for Quest too), unzip it and run **VampireSurvivorsVRMod-Setup.exe**. **HOW TO** in it shows how to switch on USB debugging on the phone and the headset.
2. Connect the phone and press **COPY THE GAME**.
3. Connect the headset and press **INSTALL**. After that the game starts on the headset, without the PC or the phone.

Good to know:
- It works on Pico 4, and on Quest as reported by a player. It is still a test version: if something goes wrong, please report it with the zip from **SAVE LOGS**.
- DLC does not come along, neither from Steam nor from Google Play. The headset has its own save.
- No bHaptics on the headset yet.

## In the game
| | |
|---|---|
| **Key left of 1**, gamepad **Select**, or VR **Y** / left stick click | VR settings |
| Left stick | move |
| Right stick, or **Q** / **E** | turn in 1st and 3rd person |
| Right stick | aim on the table |
| VR controllers | aim in 1st and 3rd person |
| **Right stick click**, or **F8** | change the view: table, 1st person, 3rd person |
| **F9**, or hold the right stick down | recentre |
| **F10** | next table preset |

All keys can be changed, in the VR settings or in the launcher. The other controls are under **CONTROLS** in the launcher.

## Problems
Press **SAVE LOGS** in the launcher and describe the problem under [Issues](https://github.com/Laffer/VampireSurvivorsVR/issues). The logs can contain folder names from your PC, so look through the zip before you share it.

Known limits: the solid scenery is worked out from the game's pictures, so now and then a wall is too low or a roof stands up.

## Support
The mod is free. If you enjoy it and feel like it, you can buy me a coffee on **[Ko-fi](https://ko-fi.com/laffer84178)**. No pressure.

---
This is an unofficial fan-made mod, not connected to poncle, the makers of Vampire Survivors. You need your own copy of the game.
