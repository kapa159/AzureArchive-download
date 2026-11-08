# Manifest Generator — Phone Guide

First, make sure the folder you are turning into an AAECP contains all of these subfolders:

- `characters` (character portraits)
- `bgms` (background music)
- `bgs` (background images)
- `sounds` (sound effects)
- `popups` (popup images)

The contents of those folders are the resources you collected for building your AAECP.

## Portrait folder rules

1. **Each character's portrait files must sit in their own folder** under `characters`. For example, 星野.skel (skeleton), 星野.atlas (atlas), 星野.png (texture) and 星野-avatar.png (avatar) must all go inside `characters/星野/`. **Do not drop other characters' skeleton files into that folder.**

2. Character folder names follow the pattern **name\_club**, joined by an underscore typed with the English input method. If the character has no club, leave it out. For example: `星野_对策委员会` and `星野`.

## Steps

1. Open the **Manifest Generator** app
2. You will see "选择 overrides 文件夹并生成 manifest.json" together with two buttons: "选择 OVERRIDES 文件夹" and "生成 MANIFEST.JSON"
3. **First confirm the exact path** of the folder you are turning into an AAECP, and remember it
4. Tap the first button, navigate to that path in the file picker, then tap "使用此文件夹"
5. The app scans every resource in that folder and organises them
6. Tap the second button
   - If `manifest.json` already exists, the app asks you to move it elsewhere. Do that, come back, and tap the third button that appears: "重命名为 MANIFEST.JSON"
7. The result should show a count of entries per folder and confirm that the json file was written into that folder

## About this tool

This tool was made by **Gekkoya** member "见许多人", after seeing many people unhappy with their own AAECP work. The goal is to make it easier for everyone to build an AAECP that suits their own taste.

**Please do not take a Gekkoya-made AAECP, modify it, and claim it as your own** — that shows no respect for the people who built it.
