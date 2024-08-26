## NOTE: This page is outdated as of August 25, 2024. Please use v1.2's interactive Tutorials in place of this guide.

This guide is accurate up through v1.1.0 Beta 4

# Getting Started with Continuum Launcher

Quick Note: Continuum may be flagged as a virus, this is a false positive. Continuum just isn't signed and isn't "commonly downloaded". Building and running from the code is always an option as well.

Before running Continuum, please ensure that Xenia and/or Xenia Canary are present in the Apps\Xenia and Apps\Canary folders, respectfully. Only the executables are required.

Make sure to have Xbox 360 game files from an Xbox 360 console ready to go. When opening Continuum for the first time, it should look something like this:

<img width="861" alt="image" src="https://github.com/Littleozzz10/Continuum-Launcher/assets/41541673/a7eeffcf-07ee-4d10-a8a2-9696eb2a1c2f">

You can access Continuum's menu by right-clicking, pressing the Backspace or Escape keys, or pressing the Back button or B button on an Xbox controller:

<img width="857" alt="image" src="https://github.com/Littleozzz10/Continuum-Launcher/assets/41541673/a2ceda99-e377-4ad2-957d-6b4b0d96a94d">

## Adding and Removing Games

From the Menu, click the 'Add a Game' button. Two methods of adding a game are available: Manual Import and Import From STFS

<img width="863" alt="image" src="https://github.com/Littleozzz10/Continuum-Launcher/assets/41541673/6c853e66-82e1-4b9b-8461-debb66571933">

When possible, an STFS Import should be used. As long as the game file is an original STFS file (An unmodified file straight from an Xbox 360 console), Continuum will be able to automatically pull the game's display name, title ID, and icon from the file.
From there, a text prompt will appear asking for the filepath to the new game's file:

<img width="860" alt="image" src="https://github.com/Littleozzz10/Continuum-Launcher/assets/41541673/e30b3665-5a64-4b16-bce7-10a0ac0a9553">

This is where the filepath (preferably absolute) to the game will go. Note that Ctrl+V can be used to paste, and quotes will be removed so that Windows' 'Copy as Path' can be used. Click Done (or Ctrl+Enter) to save the filepath. Continuum will then show the display name and title ID of the given game through a prompt. If the 'Yes' button is clicked, the game will be added to the database and you can further edit game data:

<img width="860" alt="image" src="https://github.com/Littleozzz10/Continuum-Launcher/assets/41541673/18f218bb-1db7-4874-8d33-02e99152900a">

Cover art can be added in the 'Edit Filepaths' section. Launch Settings allow changing Xenia settings specifically for that game. Categories allow you to organize games in Continuum. Executables are additional STFS game files or extracted XEXs that should be tied to the game and use the same settings.

Note that any window in Continuum can be closed with the same keys/buttons used to open the Menu. Once the Manage window is closed, Continuum's dashboard should update with the new game:

<img width="862" alt="image" src="https://github.com/Littleozzz10/Continuum-Launcher/assets/41541673/efd6e1f8-6702-4909-986d-bc010ef4dcb7">

However, there's still a blank game leftover. Once a game has been added, this placeholder game can be removed without issue. To do so, click on the placeholder game. This will take you to the launch screen:

<img width="862" alt="image" src="https://github.com/Littleozzz10/Continuum-Launcher/assets/41541673/3909dbba-14f4-40f9-b66f-deddd6b25e70">

Click the 'Manage Game' button. The Manage screen will once again appear. Now click 'Manage Executables', and the following screen will appear:

<img width="860" alt="image" src="https://github.com/Littleozzz10/Continuum-Launcher/assets/41541673/1ce71efb-640f-4f19-a3bf-5e2429a6c8e8">

Normally, this is where executables are added and deleted. However, this is also where games themselves are deleted. When on the main executable (The only one, if no more have been added), the 'Delete Executable' button will instead delete the game. When prompted for assurance, click 'Yes', and the placeholder game will be removed:

<img width="862" alt="image" src="https://github.com/Littleozzz10/Continuum-Launcher/assets/41541673/03bfba28-c68a-475c-8745-c98d84881bb7">

## Editing Launcher Options

In the Menu, click 'Launcher Options'. The following screen will appear:

<img width="863" alt="image" src="https://github.com/Littleozzz10/Continuum-Launcher/assets/41541673/d28e3797-2850-40dc-913b-8322f01e3aad">

From here, you can edit any of the launcher's options. Note that all Xenia settings in these menus are applied globally, meaning they are applied across all games.

## Installing DLC and Title Updates

NOTE: 'xenia-vfs-dump.exe' from the latest Xenia release must be inside the Apps\Dump folder for this feature to work, and the 'Consolidate Saves' option must be ON (Default is on)

After importing a game into Continuum, in the Menu, click 'Manage Data'. The following screen will appear, with contents unique to your configuration:

<img width="859" alt="image" src="https://github.com/Littleozzz10/Continuum-Launcher/assets/41541673/4dda5522-fe52-4850-8459-f20937ee0905">

Click on the game you want to install content for. A listing of all the game's available content will be shown in the next window, assuming the game and its data is still in the original folder and naming structure from the Xbox 360, as such:

<img width="539" alt="image" src="https://github.com/Littleozzz10/Continuum-Launcher/assets/41541673/ffaea033-2eaf-4379-bae6-0afa84202720">

<img width="860" alt="image" src="https://github.com/Littleozzz10/Continuum-Launcher/assets/41541673/fbada7d1-da4e-4025-b685-3d1f6d5b8441">

Now, click on an applicable DLC or Title Update, and a prompt will appear asking to import the content into Xenia. After clicking 'Yes', the content will be extracted and imported for use in Xenia Canary. After refreshing the file manager, it should reflect the changes:

<img width="859" alt="image" src="https://github.com/Littleozzz10/Continuum-Launcher/assets/41541673/9253a239-bf7f-44a6-b886-a92278a2e373">

Clicking on the new 'Imported DLC' item will allow you to delete it. The same process can be used for deleting any temporary Xenia data.

### Additional Notes

See the [FAQ](https://github.com/Littleozzz10/Continuum-Launcher/wiki/FAQ) for more information, or alternatively, this [YouTube video](https://www.youtube.com/watch?v=23dU4gZI3bE).