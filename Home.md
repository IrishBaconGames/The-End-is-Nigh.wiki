# Preface

Have you ever felt like the Main Quest of Skyrim didn’t really matter? Like doing Dawnguard whenever you got around to it? Like you could skip the Main Quest completely, you haven’t seen any dragons since Helgen, It’ll be fine…

NOT ANYMORE

This Modlist will put you in a world that is about to be destroyed by Alduin, the world eater. He’s set to destroy the world one year from the start of the game. Meanwhile, Lord Harkin is busy trying to sacrifice his daughter to bring about eternal darkness for all of Tamriel. 
The people of Skyrim seem oblivious to these soon to be disasters. They want you to rebuild Helgen, find Forgotten Cities, save the Dark Brotherhood, get a job as a museum curator, and whatever you do...Don’t Be a Milk Drinker! All while trying to sort out a Civil War between one group of imperialistic scum who are banning freedom of religion, and another group of scum who would tear the empire apart and make everybody weaker against the Aldmeri Dominion.
The End is Nigh. The world is a mess. We Need a Dragonborn. We Need YOU!

# Requirements

This modlist is built entirely around Skyrim’s Anniversary Edition. Pirated copies will not work. You will need to have all of the Creation Club Content for Skyrim Anniversary Edition. We are not turning back the clock to previous editions of Skyrim, and I’m not trying to maintain modlists for SE, AE, AE without additional CC, Best of both worlds, VR, etc.

This Modlist can be played as is or used as a starting point to your own modlist. If you choose to modify the modlist, you will be responsible for it. There are tons of modding tutorials online. Watching, reading and understanding them will make you a better modder.

# Installation

## Installing Microsoft Visual C++ Redistributable Package
You probably already have this installed. The package is required for MO2, and you can download it from: 
https://docs.microsoft.com/en-US/cpp/windows/latest-supported-vc-redist?view=msvc-170

## Steam Config

### Disable the Steam Overlay

The Steam Overlay can cause issues with ENB and is recommended to be turned off.
Open the Properties window (right-click the game in your Library->Properties), navigate to the General tab, and un-tick the Enable the Steam Overlay while in-game checkbox.

### Change Steams Update Behavior

Bethesda is still making Skyrim “Just Work”. Whenever the game updates, the entire modding community goes batshit for the next one or two weeks because some mods need to be updated to the latest game runtime version.

To ensure that Steam does not automatically update the game for you, head over to the Properties window, navigate to the Updates tab and change Automatic updates to Only update this game when I launch it. It would be best if you also disabled the Steam Cloud while you're at it.

Another problem with Steam is that if you have it installed with it's suggested paths, your first Steamlibrary will be in your Program Files folder which is a protected folder. Moving your Steamlibrary out of your Program Files folder is a must for a working modded experience. If you need help with this : https://help.steampowered.com/en/faqs/view/4BD4-4528-6B2E-8327

## Clean Skyrim

I highly recommend uninstalling the game through Steam, deleting the game folder, and reinstalling it. You should also clean up the Skyrim Special Edition folder in Documents/My Games/ by deleting its contents.

## Start Skyrim

After you have done everything above and got a clean SSE installation-ready, start the Launcher and let it do the initial graphics check. Do not worry about this part as the installation will replace these graphics settings, then Start Skyrim.

Now, log in to the Creation Club and download all of the Creation Club content.

Next Launch a new game. Start the wagon ride into Helgen. As soon as available hit escape and exit the game.

## Using Wabbajack

### Preparations

Grab the latest release of Wabbajack from: https://github.com/wabbajack-tools/wabbajack/releases

Place the Wabbajack.exe file in a working folder. This folder must not be in a common folders like your Desktop, Downloads, or Program Files folder. It's best to create a Wabbajack folder near your drive's root level like C:\Wabbajack or D:\Wabbajack

### Downloading and Installing

The download and installation process can take a very long time, depending on your system specs. Wabbajack will calculate the number of threads it will use at the start of the installation. To have the highest amount of threads and fastest speed, it is advised to place the working folder on an SSD.

### Open Wabbajack

Click Browse Modlists and download The End is Nigh from the Modlist Gallery. Wait until you are forwarded to the next window.

Adjust the download and installation paths. The recommended Installation Path is a blank folder at the root of a drive, such as D:\The End is Nigh. The Download Path will update automatically. You can move it elsewhere if you want.

Click the Go/Begin button.

Wait for Wabbajack to finish.

### If Installing From Nexus Wabbajack File

If you manually downloaded the Wabbajack file for this modlist from the Nexus, no fears. Simply copy The End is Nigh.wabbajack into your Wabbajack folder , open Wabbajack and choose Install From Disk. Point the installer at The End is Nigh.wabbajack you just copied

### Problems with Wabbajack

There are a lot of different scenarios where Wabbajack will produce an error. Re-running Wabbajack fixes most problems and will continue where it left off, so you lose no progress.

### Could not download a mod

Check the wabbajack log for the path to the mod. If you can get to the mod. Download it manually and place it in the downloads location you specified earlier. Example: D:\The End is Nigh\Downloads

If a mod updated and the old files got deleted, it is impossible to download them. In this case, just wait until I update the Modlist.
I plan on performing minor updates to this modlist which will include updates to the mods included on the list

### Wabbajack could not find my game folder:

If Wabbajack doesn’t recognize your game try launching the game as outlined in the “Clean Skyrim” steps

# Post-Installation

## Game Folder Files

The End is Nigh uses a few mods that will be required to be moved to your Skyrim Game Directory. Copy these files into your Skyrim Game folder. Mine is at D:\Steam\steamapps\common\Skyrim Special Edition. Yours may differ. The files in the game folders are the manual installation parts of required mods like SKSE and SSE Engine Fixes. They will cause no harm 

## Creation Club

The End is Nigh uses all of the Creation Club content. It is fully integrated into Skyrim's world. The list requires all purchasable downloads or the Anniversary Upgrade to start up and play.

## ENB

The End is Nigh will work without ENB. It will look nicer, lighting will be more realistic, wet surfaces will look wet the sunrise and sunsets will be glorious if you run an ENB. Get it here:

http://enbdev.com/download_mod_tesskyrimse.htm

You’ll want the latest version, 0.473 at the time of this writing. Inside your download is a WrapperVersion folder. Inside that folder copy d3d11.dll & d3dcompiler_46e.dll. Paste both of those files into your Skyrim directory.

I will be using The Truth ENB from AFK Mods. It provides a realistic look to Skyrim that I like. It’s not too dark and is less FPS hungry than some ENBs. The Truth is not available on the Nexus. You’ll need to create a free account on AFK Mods to get it. I would have included it with this modlist, but the author did not want it distributed anywhere else. I highly recommend this ENB

https://www.afkmods.com/index.php?/files/file/2241-the-truth-enb/

If you prefer the look of another ENB, that’s fine. Get one that’s compatible with Cathedral Weathers (there are plenty). We are using Luminosity for a lighting overhaul. I mention that here because it matters to some ENBs. Luminosity is also very lightweight and doesn’t make drastic changes that should impact which ENB you choose

## Join us on Discord

If you have any questions, want to make suggestions, or just want to hang out Join us at: https://discord.gg/zYRRdjWYRJ

# How to start the game

Go to the installation folder and locate an executable named ModOrganizer.exe and launch it. Once it is launched, there will be a dropdown box on the top right and a big run button right next to it. Make sure it is set to The End is Nigh by selecting it in the dropdown box and then hitting the run button.

## Screen Resolution

In Mod Organizer, Click the down arrow on the puzzle pieces and go to INI Editor. On the skyrimprefs.ini tab iSize H=xxxx and iSize W=xxxx. Change these values to change what resolution you want to run the game at. Right above those entries are the entries for running fullscreen and borderless if you want to change them

# Updates

If this Modlist receives an update, please check the Changelog before doing anything. Always backup your saves or start a new game after updating.
Wabbajack will delete all files that are not part of the Modlist when updating!

This means that any additional mods you have installed on top of the Modlist will be deleted. Your downloads folder will not be touched!

Updating is like installing. You only have to make sure that you select the same path and tick the overwrite existing Modlist button.

I plan on making minor updates available as mods in this modlist get updates and new compatibility patches or bug-fixes become available. 
If you have a suggestion for a mod to add to the list contact me thru my YouTube Channel: https://www.youtube.com/channel/UCgoL_T1labzA23BEiOj12UQ
 
If I like your suggestion and it fits the overall theme of this modlist and it plays nice with other mods I may add it to future versions 

# Noteworthy Mods

The End is Nigh is a modlist built around a simple truth: The world is going to end. None of the NPCs seem to realize the magnitude of dragons returning or the frequency of vampire attacks. It’s up to you to save them. You’ll have more tools and play-styles available to you than vanilla Skyrim

End Times and End Times of Dawnguard are both included to give some urgency to getting those quest lines done before the world ends. All of the major quest-lines from Skyrim have been reworked to add depth and choices in a lore friendly manner. Legacy of the Dragonborn and MOST of the mods it supports and add displays for are also included in this modlist. 

Gameplay has received a face lift from a number of mods. I wanted a Vanilla Plus and more interesting feel to the systems put in place by Bethesda, while staying in line with their core game design. Every gameplay system that has been overhauled for the player is also available to NPCs. I wouldn’t call this a hardcore, over-the-top difficult modlist, but it’s not built to be super-easy either. The major work in gameplay overhauls is done by Vokrii, Odin, Skyrim Reputation, Trade and Barter, Morningstar, Evenstar, Wintersun, Summermyst, Sacrilege, Growl, and Wildcat

NPCs have been overhauled by many different mods Including Fresh Faces, Kalilies, Pandorable’s, and  Bijin. Interesting NPCs, Citizens of Tamriel and AI Overhaul are also in the mix. There are a few mods added to expand the dialogue system is Skyrim, so NPCs and Player characters will have more dialogue options.

If the End id Nigh, you might want some friends at your side. We will be using Improved Follower Dialogue - Lydia, Serana Dialogue Edit, and Serana Dialogue Add-On to make Lydia and Serana more interesting. We can also invite Hoth, Lucien, Recorder, and Sofia along for our journey. Nether's Follower Framework is a great way to control multiple vanilla followers. I don't suggest using it to control Hoth, Sofia, or Lucien. I haven't had any problems importing Recorder into the follower framework.

Enemy NPCs have been overhauled using Forsworn Skinchangers & Gravesingers, OBIS, Rogues 'n Raiders, Vampires Clans and Bloodlines, DUI, and DERP. All of those mods will be buffed up by Know your Enemy and Skyrim Revamped. Many radiant quest areas have been reworked and can be claimed for local factions using the Lawbringer series.

This modlist has received a full graphical overhaul. I chose to use 2k texture packs to keep the game playable on most computers. The heavy lifting here is done mostly using Project Clarity for cleaned up baseline textures. Rally’s All the Things, Skyrim 2018, 2020 and various Cathedral mods are used as a baseline for texture overhauls. I rely on big packs and load order for texture overhauls and have not gone after too many specific one texture item mods to save on disk space (see hardware requirements below).

This modlist has full seasonal support. The game starts on the first day of fall. Winter will look a lot colder, spring will arrive, summer will have beautiful weather. I hope you’ve got the main story line at least close to done... Seasonal support is added with Cathedral Weathers and Seasons, Seasons of Skyrim, Shrubs of Snow, and Turn of the Seasons. These mods are fully supported with XLODGen and DynDOLOD configured to work with our map mod: A Clear Map of Skyrim and Other Worlds

Town locations and building interiors have been reworked using JK’s Skyrim. All vanilla houses have been updated and will allow for adoption of up to 6 children

The full Modlist and Load order are avalable on Load Order Library: https://loadorderlibrary.com/lists/the-end-is-nigh

### Endorsements

Now you’ve got the modlist installed and running. You have Mod Organizer open and you can see all the mods in this list. Do me a favor. You see the hearts next to the mods? Click on them. This will send endorsements out to the mod authors who created them and is an easy way to say thanks to them for all the hard work they did for free. Skyrim has the best modding community I have ever seen. They have kept this game alive for over ten years patching Bethesda’s work, making the game look better, run smoother, adding content to quests, objects, NPCs, gear, gameplay overhauls, and building compatibility patches to get their mods to work well with each other. All they ask is for an endorsement for their work. I call that a bargain. Especially when The End is Nigh...

# Hardware Requirements

I am playing this modlist on a fairly new, fairly high end laptop running an Nvidia 3080 mobile. Playing at 4k with ENB on, letting Dyndolod do it’s thing and recording I get around 45-55 FPS moving around outside of Whiterun. The area outside of Whiterun is very busy in this game and is one of the most taxing areas to test the FPS. I recommend a computer with at least 6GB of dedicated Video RAM and 16GB of RAM.

This Modlist requires 250 GB of Drive Space. I strongly recommend an SSD or M.2 Drive with at least 270 GB of free space. The Downloads folder is just under 100 GB. If you choose someplace other than default download location you will be able to use about 100 GB less space

If your performance is too low you can download Bethini and try medium settings or try turning down your resolution to 1440p or 1080p
Bethini link: https://www.nexusmods.com/skyrimspecialedition/mods/4875

If your performance is still too low you can disable/delete the ENB. The Game should play just fine. You’ll be missing out on better lighting, wet objects actually looking wet, Sunlight breaking through the clouds, all the ENB light effects in the game etc. But the game should still work just fine.

## Ultrawide Options

If you have an ultrawide monitor (21:9), the UI will be off. For widescreen support replace the interface mods with compatible versions. There is a mod page for patches for pretty much every interface mod.

https://www.nexusmods.com/skyrimspecialedition/mods/1778

Read the mod page and follow the instructions.

I do not have a widescreen monitor, therefore I cannot offer much in the way of support. I would install the necessary files through Mod Manager Download button. Use the drop down arrow to give each individual patch the correct name in Mod Organizer and place it immediately below the mod it is patching on the left hand side of Mod Organizer. If the original mod now has a lightning bolt with a minus symbol that’s OK. Just means some stuff is being overwritten by the mod you just installed. If the Lightning bolt is white, that means the entire mod has been replaced and the original can be safely disabled

The right hand side of Mod Organizer is the order your plugins get loaded. You’ll need to move the newly installed plugin immediately below the plugin it is patching or replaced. Your other option is to download LOOT and let it auto-sort your plugins. Most mod list authors would not endorse this...but it’s easy and pretty accurate on the correct order to load your plugins

https://www.nexusmods.com/skyrimspecialedition/mods/1918

While I can’t offer a lot of support for widescreen because I can’t test. I can provide you with a list of the mods we are running, so you’ll know what patches you need:
Complete Widescreen Fix for SkyUI 5.2 SE Alpha- 2560x1080
Better Dialogue Control Widescreen Fix
Better MessageBox Control Widescreen Fix
Creation Club - Widescreen Fix
Opt. 3 - Larger MCM Menu for SkyUI - Widescreen Fix for version 1.2
Race Menu SE - Widescreen Fix
SkyHUD 0.90.1B - High Resolution Widescreen Fix
SkyUI - Survival Mode Integration - Widescreen Fix
Widescreen Fix for SkyUI SE - Flashing Savegames Fix
Campfire 1.12.1 and Frostall 3.4.1SE - Unofficial SSE Widescreen Fix 
***We are NOT running Frostfall, We ARE running Campfire, run at your own risk***

# Modding the Modlist

This modlist is provided as-is. I am not responsible for how well it plays on your system. I am not responsible if you become addicted to gaming. I am not responsible for your real life or gaming decisions. I am not responsible for tying your shoes or making sure you eat your veggies. I am not responsible for any changes you make to this modlist. It is provided as-is for myself and others to enjoy playing and have a good time.

I’ve included the download links for the tools I used in the creation of this modlist. Download the stand alone versions of all of the tools. I strongly suggest creating a tools directory and adding any tools there. Add them to Mod Organizer using the gears icon on the upper left. Add the tools executable (.exe files) and the location where you put this modlist to your Windows Defender exception list before running them. That will save lots of problems.
There are some things you should know if you want to make any changes to this modlist:

Most modlist authors don’t want people using LOOT. LOOT is a good tool for load order optimization and a good reminder to get certain compatibility patches for conflicting mods. It is not perfect however. Most of the items reported are problems reported by other community members. This modlist was sorted with LOOT with no extra sorting rules or metadata edits. It should be safe to sort with LOOT. I would recommend using LOOT if you’re going to add more than a mod or two.

https://www.nexusmods.com/skyrimspecialedition/mods/1918?tab=files

I have manually edited/fixed a few mods with unresolved errors using Xedit. This was done to provide stability. Unresolved errors cause game crashes. Game crashes may already be a thing because...Skyrim, and 600+ mods, and Creation Club. We don’t want to add more instability. Xedit is an insanely useful tool. Get it if you’re going to make any changes. Learn to look for bad conflicts. Check your installed mods for unresolved errors and either fix them or don’t run them

https://www.nexusmods.com/skyrimspecialedition/mods/164

As of this writing the “Active” plugin count is 250. 254 is the maximum allowed. If you think you might go over you’ll need to start Merging (YUCK!!!) or “eslify” some of your active mods to get the count down. I suggest adding this script to your SSE Edit:

https://www.nexusmods.com/skyrimspecialedition/mods/27568

When making any of these changes, disable Nemesis, Smash, Bash, Synthesis, XLODgen, Texgen, and Dyndolod under “finishing Line” on the left hand side of Mod Organizer. Do these steps in order. Your outputs will be placed in the overwirite mod at the very bottom. Replace the original content from there with your newly created content after each step and enable your new mod

If you’ve changed any animations you’ll need to run Nemesis. Nemesis is already in this modlist. You will need to add the executable to mod organizer. Here’s a tutorial. You only need from 3:30 on:

https://youtu.be/iEgndAj1jKk?t=213

If you’ve changed ANYTHING. You need to create a new SMASH Patch. Watch the tutorial listed below. After the Smash Patch is complete. I open it in SSE Edit and remove any leveled records. After that right click on the smashed patch.esp and choose “clean masters”. Next you’ll want to right click on it again and check for errors. SSE Edit should report 0 errors. If you have errors in any of you’re generated patches: Fix them, you’ll thank me later

https://www.nexusmods.com/skyrimspecialedition/mods/39378

https://www.youtube.com/watch?v=l39VMssZmjE

If you’ve Changed Anything, You’ll need a new Bash Patch. Download and install Wrye Bash Use the rebuild patch option at the very bottom of your load order. Uncheck EVERYTHING except: Tweak Assorted, Tweak Settings, Contents Checker, and Timescale Checker. Lots of “tweaks” in Wrye Bash make the game incredibly easy. Don’t be tempted to ruin the game by making it too easy. I only use the following:

Tweak Assorted → Magic: Summoning Absorption Fix
Tweak Settings → AI: Max Active Actors (100)
Tweak Settings → Actor: Merchant Restock Time (1 day)
Tweak Settings → Arrow: Speed (1.4)
Tweak Settings → Combat: Disable Projectile Dodging
Tweak Settings → Combat: Max Actors (80)
Tweak Settings → Crime: Pickpocketing Chance (0% to 100%)
Tweak Settings → Msg: Cannot Equip Item Fix
Tweak Settings → World: Timescale (10)

https://www.nexusmods.com/skyrimspecialedition/mods/6837

If you’ve changed anything you’ll need a new Synthesis Patch. Synthesis is great for building a consistency/compatibility patch. The more things you add for Synthesis to “fix” and the bigger your load order, means the more things it has to fix and your Synthesis Patch is going to end up with a lot of masters. No .esp can have more than 255 masters. Be careful not to add too many things to your Synthesis Patch, or find tutorials for how to run multiple Synthesis patches to get around the 255 limit. We’re using Synthesis to provide the following patches:
![](https://staticdelivery.nexusmods.com/mods/1704/images/65557/65557-1648333075-1748480950.png)

https://github.com/Mutagen-Modding/Synthesis/releases

Hopefully you did not add, delete, or modify anything that changed World or Cell records. If you didn’t Good Job! Re-enable xLODGen Output, TexGen Output, DynDOLOD Output

Oh Wait. You DID change Mods that change World and Cell Records. You Poor Unfortunate Soul.

Re-enable the mods: xLODGen Resource - SSE Terrain Tamriel and Landscapes - Cathedral Concept LODS. Unhide any hidden contents in these mods. On the right hand side move SSE-Terrain-Tamriel.esm to the very top of the load order, right after the Creation Club stuff. I had the content hidden so nobody would accidentally turn them on and wreck their games. When you’re done Creating a new DynDOLOD Output, hide the resources inside these mods again and disable them.

You Will Need to Run xLODGen and DynDOLOD. This is normally time consuming like ½ hour for XlodGen and another ½ hour for Dyndolod. But we’re running seasons mods and A Clear Map of Skyrim. First go get your tools and get them installed into Mod organizer

https://www.nexusmods.com/skyrimspecialedition/mods/32382?tab=files

Grab Version 3 under Misc Files. Your Resources and any other LODS you need are already included in the Modlist

https://stepmodifications.org/forum/topic/13451-xlodgen-terrain-lod-beta-93-for-fnv-fo3-fo4-fo4vr-tes5-sse-tes5vr-enderal-enderalse/

If you’re still using a Clear Map mod. The mod author put up detailed instructions for getting that mod to run with XLODGen and Dydolod. Follow the instructions for both Dyndolod and XLODGen. The only change to the instructions is Running XLODGen twice with different settings for different season and their worldspaces

xLODGen fails to run completely with one run of the program with all of the seasons and all of the worldspaces checked. Here’s how I do it with two different runs:

1.) Run xLODGen with the setting suggested by the author of a Clear Map, click on all the worlds on the left hand side, but only use the default under seasons. Do NOT check any of the actual seasons

![](https://staticdelivery.nexusmods.com/mods/1704/images/65557/65557-1648333080-892552777.png)

2.) By default xLODGen writes to the overwrite folder. Remove all the contents from the original xLODGen Output mod then cut the contents from your overwrite folder and paste them in the xLODGen Output mod

3.) Run xLODGen again. Only check the world spaces included in po3_SeasonsOfSkyrim.ini inside your Seasons of Skyrim mod. This Time We’re going to create LODs for all of the seasons, so check off the appropriate boxes under seasons and generate your LODs

![](https://staticdelivery.nexusmods.com/mods/1704/images/65557/65557-1648333085-1075493951.png)

4.) Once again, open your overwrite folder explorer. Cut the contents. Open the mod you created in the last step. Paste them into that mod. Overwrite files if prompted. xLODGen only creates meshes and textures it is OK to put them all together. Here’s a forum post with some questions about xLODGen and season support. Note the response by Sheson (The Creator of both Dyndolod and XLODGen)
5.) Follow the Road Generation Instructions from A Clear Map.

xLODGen is done and enabled, now it’s time to run TexGen. TexGen is pretty simple, straightforward, and quick to run. Here are my settings:

![](https://staticdelivery.nexusmods.com/mods/1704/images/65557/65557-1648333080-2124897872.png)

When TexGen is complete remove the original TexGen Output mod. Then use Mod Organizer’s add a mod button. Point it to the zipped Texgen output inside your DynDOLOD folder, and add/enable the mod

Next up is DyDOLOD. DynDOLOD is not that hard to set up... if you’ve done everything correctly. It is very time consuming to run and it will fail if mods have certain errors. This can be frustrating. I would rather crash now and get the problems fixed than constantly crash later and not be able to complete my play-through. Learn to use Xedit, use it to check for errors and learn what errors are important. You don’t want to get 4+ hours into running Dyndolod to have it fail. Be Sure you’ve followed the DynDOLOD instructions on a Clear Map’s page...Anyways, here’s the settings I used:

![](https://staticdelivery.nexusmods.com/mods/1704/images/65557/65557-1648333075-1689231561.png)

When Dyndolod is complete, remove the original DynDOLOD Output mod. Then use Mod Organizer’s add a mod button. Point it to the zipped DynDOLOD output inside your Dyndolod folder, and add/enable the mod. 

