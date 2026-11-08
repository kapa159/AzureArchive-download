# Manifest Generator — PC Guide

Drag `Generate-Manifest.ps1` into the folder you are turning into an AAECP, and make sure that folder contains all of the following subfolders:

- `characters` (character portraits)
- `bgms` (background music)
- `bgs` (background images)
- `sounds` (sound effects)
- `popups` (popup images)

The contents of those folders are the resources you collected for building your AAECP.

## Portrait folder rules

1. **Each character's portrait files must sit in their own folder** under `characters`. For example, 星野.skel (skeleton), 星野.atlas (atlas), 星野.png (texture) and 星野-avatar.png (avatar) must all go inside `characters/星野/`. **Do not drop other characters' skeleton files into that folder.**

2. Character folder names follow the pattern **name\_club**, joined by an underscore typed with the English input method. If the character has no club, leave the underscore and the club part out. For example: `星野_对策委员会` and `星野`.

## Steps

1. Right-click inside the folder containing the script and choose "Open in Terminal"
2. Drag the script into the terminal window (Windows PowerShell) and press Enter
3. If `manifest.json` already exists, you will see:

   > If manifest.json exists, the script produces generated_manifest.json instead,
   > asks you to back up the original, and renames the generated file once you press Enter.

   Back up the original json file and press Enter to continue.
4. The result should print a count of entries per folder and confirm that the json file was written into the `overrides` folder.

Once you see that, you have finished the trickiest and most error-prone part of building an AAECP: writing the json file that AA reads.

## About this tool

This tool was made by **Gekkoya** member "见许多人", after seeing many people unhappy with their own AAECP work. The goal is to make it easier for everyone to build an AAECP that suits their own taste.

**Please do not take a Gekkoya-made AAECP, modify it, and claim it as your own** — that shows no respect for the people who built it.
