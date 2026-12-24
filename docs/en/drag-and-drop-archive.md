---
title: Liberty Drag-and-Drop
description: A complete ready-to-play modpack for the best singleplayer-only GTA IV campaign experience
---

# Liberty Drag-and-Drop { data-search-exclude }

Liberty Drag-and-Drop (previously Drag-and-Drop Archive, also known as Gillian's Modpack but it's done by more people now) is a complete ready-to-play modpack for the best singleplayer-only GTA IV campaign experience. All you have to do to install it is just drop the files into the game folder and do a few extras - thus the name.

!!! warning ""
    Make sure the **prerequisites are met** and **preparation was done**. If you missed one of the steps, you may encounter issues using this archive and won't receive support.

    [:material-page-first:Introduction: Prerequisites</br>](index.md#prerequisites){ .md-button } [:material-page-first:Preparation</br>](preparation.md){ .md-button }

---

## Review videos

If you want to get familiar with the modpack before installing it, I recommend these videos:

<div class="video-row">
<lite-youtube videoid="lzEbEIGlIRs" title="The definitive way to play GTA IV" playlabel="Play: The definitive way to play GTA IV"><span class="lyt-author">catsmackaroo</span></lite-youtube>
<lite-youtube class="video-featured" videoid="ed3mmDQISik" title="Fixing and Improving GTA IV on PC (With Mods)" playlabel="Play: Fixing and Improving GTA IV on PC (With Mods)"><span class="lyt-badges"><span class="lyt-star" role="img" aria-label="Favourite"></span><span class="lyt-author">Not AJ</span></span></lite-youtube>
<lite-youtube videoid="fvCPz3Fxj0w" title="BEST Way to Play Grand Theft Auto IV" playlabel="Play: BEST Way to Play Grand Theft Auto IV"><span class="lyt-author">Retro Renew</span></lite-youtube>
</div>

---

## Installation { data-search-exclude }

??? question "Is there anything simpler and easier to run?"
    Yes, you can actually just install [FusionFix](essential-modding/fusionfix.md) and [Various Fixes](essential-modding/various-fixes.md) alone to fix, like, 90% of the game, with much better performance and stability. You can also use [TJGM's Drag 'n Drop Archive](https://tjgm.dev/resources/gtaiv/TJGM%27s-Drag-n%27-Drop-Archive/) that has a few more mods that basically act as an essentials-only pack, or a lite version of my modpack if you will.

    You may then ask - "then what is the point of this modpack?" - and my answer would be mostly personal, really. This modpack is designed to include every community fix and basic enhancement that I found worthy to compile a personal, "ideal" and "definitive" experience with every nook and cranny fixed, but it may not necessarily be the best option for you if you don't have OCD about tiny issues, inconsistencies and unused content that you could be using or fixing. If you need any convincing, you could check Not AJ's video above that goes in-depth about what sets this modpack out from simply using the two mods above, but I can't force you to use this or consider this the best option. Suit yourself, as they say.

!!! question "Which game version to pick?"
    The following selector is for the game version - see [here](downgrading/downgrading-the-game.md#game-versions) for their base differences. The mods in the archives are mostly identical, but **1.0.8.0 includes more Quality of Life changes and removes the Rockstar Games Launcher DRM, while 1.2.0.59 is considered to be a more stable, polished and overall more of a vanilla-faithful experience.**

    My personal preference for a first-time vanilla-faithful playthrough is the Faithful Complete Edition archive, and the Vanilla+ modpack for a replay of the game, as it noticably changes the gameplay mechanics and balancing. Do note, however, that Vanilla+ is a lot more demanding on performance.

=== "Faithful Complete Edition (1.2.0.59)"
    Last updated: **[24.12.2026](#changelog)**

    !!! warning ""
        - **This archive does NOT provide the best possible performance - in fact the performance will noticeably drop - the goal is first and foremost to provide the best vanilla-faithful experience.** If you just want the best performance - mod the game manually.
        - **Do not expect support if attempting to install any more mods that aren't from [additional mods](#additional-mods) - you will likely be denied.**
        - Do not attempt to install this version on a downgraded copy. **The archive has to be installed on a clean copy.**
        - If using Linux, skip steps 3-6, [apply launch options manually](additional-setup.md#launch-options) and [install `d3dx9_43` to the Wineprefix of GTA IV](essential-modding/fusionfix.md#ff-linux). I would additionally recommend to use [Proton-GE](https://github.com/GloriousEggroll/proton-ge-custom/releases) (can be installed using [ProtonUp-Qt](https://davidotek.github.io/protonup-qt/)) too to improve stability and getting the ability to use Independence FM.
        - To remove Rockstar Games Launcher, you can install [RGLess](additional-setup.md#removing-rockstar-games-launcher-from-complete-edition-12059)

    1. [Download the archive](https://www.mediafire.com/file/q4qk8egwsjhmcfd/1.2_archive.7z/file) (mirror unavailable) (5.3GB, SHA512: ~`bd578c9a431d8ffbc83c5bc2407d6455c2ec502f0d9eba125a1fdd768f949a1a2253c2632aa2567b9c333ee09b5269c71bceae721efb07e0e93a67478d929706`~).
    1. Extract the :material-zip-box:`1.2 archive.7z` archive into the game folder (the one that includes :material-file:`GTAIV.exe`).
    2. Launch :material-file-download:`GTAIVSetupUtility.exe`. Due to widespread confusion, I should specify that this is just a failsafe method to install DXVK and set launch options - it is **not** mandatory for modpack's functionality.
    3. Press `Open...`, select the same game folder.
    4. Press `Reinstall DXVK` and then `Setup launch options`. Configure DLSS-IV as you see fit. Don't touch the toggles unless you are confident in what you are doing.
    5. After pressing `Setup launch options` and pressing `OK` you will have launch options in your clipboard, so do one of the following:
        - **:material-steam: Steam**: Right click the game in your library, press `Properties...` and paste the contents in the `Launch options` field.
        - **:simple-rockstargames: Rockstar Games Launcher**: Open the game page in your library, open settings and paste the contents in the `Launcher arguments` field.
        - **Shortcut**: Right click on the game shortcut, click `Properties` and paste the contents at the end of the `Target` field.
    6. You are ready to play!
        - Launch the game via :material-steam: Steam, :simple-rockstargames: Rockstar Games Launcher or the `PlayGTAIV.exe` executable.
        - **In the Graphics settings, change `Graphics API` to Vulkan. If the game crashes, delete :material-file:`d3d9.cfg` and don't touch this setting.**
        - It's preferable to start **a new game**. Existing savefiles can work, but you may encounter issues. It should also be noted that the savefiles (and the place to put your own radio songs to) are now located in the :material-folder: ==Savefiles== folder inside the game folder.
        - Set `Traffic Density` to `100` to take full advantage of the custom popcycle.
        - Potential Grim is disabled for EFLC by default. Locate :material-file:`RenameToEnable.img_` in :material-folder: ==update\1 Potential Grim\TBoGT== (or TLAD) and remove the _ to enable.
        - **Do not enable `Check For Fusion Fix Updates`.**
        - If you want **more mods, check out [additional mods](#additional-mods)**.

    !!! info "Updating"
        If you're updating the archive, delete the :material-folder: ==update== folder and remove all :material-file:`.asi` files (but don't touch other ones) from the :material-folder: ==plugins== folder first.

=== "Vanilla+ (1.0.8.0)"
    Last updated: **[24.12.2026](#changelog)**

    !!! warning ""
        - **This archive does NOT provide the best possible performance - in fact the performance will noticeably drop - the goal is first and foremost to provide the best vanilla-faithful experience.** If you just want the best performance - mod the game manually.
        - **Do not expect support if attempting to install any more mods that aren't from [additional mods](#additional-mods) - you will likely be denied.**
        - Do not downgrade the game on your own. The archive already includes a downgrader. **The archive has to be installed on a clean copy.**
        - If using Linux, skip steps 3-5, [apply launch options manually](additional-setup.md#launch-options) and [install `d3dx9_43` to the Wineprefix of GTA IV](essential-modding/fusionfix.md#ff-linux). Additionally, see [Getting ScriptHookDotNet and IV-SDK .NET to work on Linux](resources/mod-dependencies.md#getting-scripthookdotnet-and-iv-sdk-net-to-work-on-linux) (or delete files & folders starting with `IVSDKDotNet`, which will remove Project Thunder and Liberty Tweaks). I would additionally recommend to use [Proton-GE](https://github.com/GloriousEggroll/proton-ge-custom/releases) (can be installed using [ProtonUp-Qt](https://davidotek.github.io/protonup-qt/)) too to improve stability and getting the ability to use Independence FM.

    1. [Download the archive](https://www.mediafire.com/file/5alzgk1aetcyptk/1.0_archive.7z/file) (mirror unavailable) (5.3GB, SHA512: ~`c323855c3ca87ebe71451498186eba56acebb26c58c7071c96a41d9151ae0bf234db46e3869c3186c1e7e95ddbac8097a0505a50395b49f5b6d0c63e6b92021e`~).
    1. Extract the :material-zip-box:`1.0 archive.7z` archive into the game folder (the one that includes :material-file:`GTAIV.exe`).
    2. Launch :material-file-download:`GTAIVSetupUtility.exe`. Due to widespread confusion, I should specify that this is just a failsafe method to install DXVK and set launch options - it is **not** mandatory for modpack's functionality.
    3. Press `Open`, select the same game folder.
    4. Press `Reinstall DXVK` and then `Setup launch options`. Configure DLSS-IV as you see fit. Don't touch the toggles unless you are confident in what you are doing.
    5. You are ready to play!
        - Launch the game via :material-steam: Steam or the `PlayGTAIV.exe` executable.
        - **If using the :simple-rockstargames: Rockstar Games Launcher**, do not launch the game via the launcher and delete :material-file:`SteamAchievements.asi` left over from older archives - [OpenPreCEPatch](../essential-modding/openprecepatch.md) handles achievements now.
        - In the Graphics settings, change `Graphics API` to Vulkan. If the game crashes, delete :material-file:`d3d9.cfg` and don't touch this setting.
        - It's preferable to start **a new game**. Existing savefiles can work, but you may encounter issues. It should also be noted that the savefiles (and the place to put your own radio songs to) are now located in the :material-folder: ==Savefiles== folder inside the game folder. Also, if you already started the game on 1.2.0.59 and want to keep playing on the same savefile, you have to [downgrade the savefile](downgrading/downgrading-the-game.md#downgrading-the-savefile).
        - Set `Traffic Density` to `100` to take full advantage of the custom popcycle.
        - Potential Grim is disabled for EFLC by default. Locate :material-file:`RenameToEnable.img_` in :material-folder: ==update\1 Potential Grim\TBoGT== (or TLAD) and remove the _ to enable.
        - **Do not enable `Check For Fusion Fix Updates`.**
        - If you want **more mods, check out [additional mods](#additional-mods)**.

    !!! info "Updating"
        If you're updating the archive, delete :material-folder: ==update== and :material-folder: ==modloader== (if exists) folders and remove all :material-file:`.asi` files (but don't touch other ones) from the game folder first.

??? bug "The game doesn't boot | The game is behaving strangely | The game is crashing randomly"
    See [troubleshooting](resources/troubleshooting.md).

    Disable mods one by one to see the culprit by deleting folders/files in the :material-folder: ==update== folder, :material-folder: ==IVSDKDotNet\scripts== folder or the :material-file:`.asi` files (most likely culprits are Liberty Tweaks, SISCO, Console Select Menu, Potential Grim or any of the additional mods you added).

    Report the issue on the [Discord server](index.md#navigation).

---

## Navigation

<div class="grid cards" markdown>

- After installing the archive, **apply optimal graphics settings**:

    [Next page:material-page-last: <br>Additional Setup: Optimal graphics settings</br>](additional-setup.md#__tabbed_2_2){ .md-button .md-button--primary }

- **If using Linux,** also apply Launch Options manually:

    [Next page:material-page-last: <br>Additional Setup: Launch options</br>](additional-setup.md#launch-options){ .md-button .md-button--primary }

</div>

---

## Modlist { data-search-exclude }

### Shared mods { data-search-exclude }

All mods in the following list are present in both archives with identical versions:

| Mod | Developer(s) | Details |
| :-: | :----------: | :-----: |
| [Radio Downgrader~23.05.2025~](https://github.com/Tomasak/GTA-Downgraders/releases/iv-latest) | Tomasak and others | A simple-to-perform radio downgrade.<br>Addon used: Restored original TBoGT Menu Vocals.</br> |
| [FusionFix~5.1.2~](https://github.com/ThirteenAG/GTAIV.EFLC.FusionFix/) | ThirteenAG, Fusion Team and others | The most essential mod: it contains a lot of fixes, improvements, new settings and also acts as a modloader. |
| [Various Fixes~2.5~](https://gtaforums.com/topic/975211-various-fixes/) | Attramet and others | A large collection of map fixes of various scale - mostly broken map textures. |
| [Trilogy Characters Fixes~custom~](https://gtaforums.com/topic/927583-grand-theft-auto-iv-and-episodes-from-liberty-city-characters-fixes/) | TheYoshiPunch, (Japan) GTA Love and others | Aims to fix the inconsistency of characters between base GTA IV and EFLC. Community addons used: Various Fixes models, [Mitch The Cop TLAD Model by Pingwinek1234](https://www.nexusmods.com/gta4/mods/963), [Johnny K Eye Color V~1.3~ by nipahtard](https://www.nexusmods.com/gta4/mods/1110), [Brucie Kibbutz TBoGT Model for IV by nipahtard](https://www.nexusmods.com/gta4/mods/988), [Eugene Reaper and Triad 1 Fix by Pingwinek1234](https://www.nexusmods.com/gta4/mods/1469) and many more individual fixes and optimizations by Pingwinek1234 |
| [EFLC Vehicle Addon Pack For GTA IV~1.2~](https://gtaforums.com/topic/972433-eflc-vehicle-addon-pack-for-gta-iv-with-proper-audio-and-naming/) | 7urbo1ag | **ONLY OPTIONALS ARE INCLUDED, NO CARS ARE ADDED**: Aims to further fix the inconsistency between base GTA IV and EFLC. Used: Fixed Infernus Exit Animations, Correct Extras on Gracie's Fetzler in 'Blog This...', Fixed ZombieB Colors in 'Was it Worth It' |
| [DLSS-IV~1.1.1~](https://www.nexusmods.com/gta4/mods/1430) | Chunk | Adds DLSS, FSR and HDR to GTA IV, which are miles ahead of the game's in-built anti-aliasing solutions. Better Cables addon used. |
| [SISCO~1.0.8~](https://www.nexusmods.com/gta4/mods/1453) | Chunk | Reduces the amount of streaming issues, if not erases them entirely, as well as raises the general limits of the game. |
| [Console Visuals~2.1~](https://github.com/Tomasak/Console-Visuals/) | Tomasak, nastyyaboi, Ash_735, Attramet, brokensymmetry and Parallellines | Ports select console visuals to the PC version. <br>Included addons: Console Fences, Console Animations, Console Peds, Console Vegetation. See [Additional Mods](#additional-mods) for more.</br> |
| [Improved Animations Pack~28.06.2024~](https://gtaforums.com/topic/958625-improved-animations-pack/#comments) | B Dawg and C1aude_III | Fixes various issues with the weapon animations. |
| [Restored Pedestrians~2.1~](https://gtaforums.com/topic/981864-restored-pedestrians/) | Attramet | Restores pedestrians that were either unused or only present in the betas. <br>Included addons: Scenario Pedestrians (only on CE), Restored Taxi Drivers, M_Y_Garbage, M_Y_Amirguard_01</br> |
| [Various Pedestrians Actions~1.7~](https://gtaforums.com/topic/976318-various-pedestrian-actions/) | Attramet | Adds, corrects and completes unfinished actions for pedestrians. |
| [Restored Vegetation~26.09.2026~](https://gtaforums.com/topic/984591-restored-trees-position/) | Attramet | Restores vegetation that was present in the betas but removed in the final release, either as an oversight or due to performance concerns.<br>Included addon: Beta Tree Positions.</br> |
| [Better Procedural Grass~2.6~](https://www.nexusmods.com/gta4/mods/1489) | mehraanakbarii | Improves the procedural grass models to look less janky and low quality. |
| [Restored Graffiti~08.11.2026~](https://gtaforums.com/topic/1005785-restored-graffiti/) | Attramet | Restores graffiti, which were completely cut out in the final build of the game. |
| [More Visible Interiors~2.0~](https://gtaforums.com/topic/974099-more-visible-interiors/) | Attramet | Makes interiors more visible from the outside, although comes with a downside of potential pop-in. |
| [Statue of Happiness LOD Fix~1.0~](https://www.nexusmods.com/gta4/mods/1756) | mehraanakbarii | Fixes the Statue of Liberty LOD. |
| [Niko's Appearance Overhaul~2.0b~](https://www.nexusmods.com/gta4/mods/961?tab=posts) | ColbyDash | Niko's texture fixes and improvements without any non-faithful changes |
| [Redone Fingerless Gloves~19.11.2023~](https://www.gtainside.com/gta4/skins/new-look-model/192441-redone-fingerless-gloves-for-niko) | BrynnaDaRosa | Fixed fingerless gloves mesh and model |
| [Higher Resolution Miscellaneous Pack~3.1~](https://www.nexusmods.com/gta4/mods/357/) | Ash_735 | Improves the texture quality of minor assets. |
| [Project Glass~10.06.2026~](https://discord.gg/gZvZmFt2p7) | DayL | Adds cubemap reflections to what otherwise is just transparent glass. |
| [Vehicle Pack~2.4~](https://www.nexusmods.com/gta4/mods/282?tab=files) | Ash_735 | Improves the texture quality of all vehicles in the game. Some textures are upscaled, some are taken from Max Payne 3 and GTA V. |
| [LibertyCityPlates~1.2.6.4c~](https://www.nexusmods.com/gta4/mods/875?tab=description) | Ash_735 | Makes license plates unique for every vehicle. |
| [Fixed License Plates Pack~1.3~](https://www.gtainside.com/gta4/cars/other/149220-fixed-license-plate-pack-v1-3/) | Thundersmacker | Adds license plates to vehicles that lack them for some reason. Additionally used [Turismo With A License Plate by Miles Dipperion](https://www.gtainside.com/gta4/cars/other/189783-turismo-with-a-license-plate). |
| [Resized Blista Compact~1.2~](https://www.gtainside.de/en/gta4/cars/188730-resized-blista-compact/) | Thundersmacker | Resizes the Blista Compact to match the real life counterpart (Honda CR-X). |
| [Potential Grim~15.01.2024~](https://gtaforums.com/topic/945227-iveflc-potential-grim/) | Lord Criminal | Adds more ped variety, corrects some ped behaviours and adds progressive gang relationships. Community addon used: [Optimized biker textures from Hardcore Lost MC by B Dawg](https://gtaforums.com/topic/945227-iveflc-potential-grim/?do=findComment&comment=1072426693). |
| [Broker Bridge and Electric Wires Appearance Fix~30.01.2026~](https://www.gtainside.com/en/gta4/mods/214695-broker-bridge-and-electric-wires-appearance-fix/) | yarrabandi | Improved shaders for the Broker Bridge. |
| [New game parameters for transport and traffic~2.4.2~](https://www.nexusmods.com/gta4/mods/616?tab=description) | Ushan27 | Increases and improves vehicle and ped variety in different regions. |
| [Fidelity Popcycle~1.0~](https://www.nexusmods.com/gta4/mods/405?tab=description) | Chunk | A vanilla-friendly popcycle that makes the city life more varied and realistic. |
| [Bullet Penetration - Minimal Edition~1.0~](https://gtaforums.com/topic/989496-bullet-penetration/) | Internet Rob | Allows bullets to penetrate glass like they do with car windshields. |
| [No Way on the Subway Continuity Fix~1.3~](https://www.nexusmods.com/gta4/mods/1502) | nipahtard | Fixes continuity with TLAD |
| [Escuela of the Sleep~1.0~](https://www.nexusmods.com/gta4/mods/507?tab=description) | ServalEd | Makes the 'Escuela of the Street' mission faster by making the driver ignore traffic laws. |
| [Clean Getaway - Destination Fix](https://gtaforums.com/topic/989680-attramets-workshop/page/3/#comment-1072596471) | Attramet | Changes the destination on the mission 'Clean Getaway' to be more accurate to the dialogue. |
| [Fusion Rain Droplets~23.12.2026~](https://github.com/ThirteenAG/FusionRainDroplets/releases/tag/gtaiv) | ThirteenAG | Adds nice water droplets on the screen. <br>==Can be disabled by deleting the `GTAIV.FusionRainDroplets` files.==</br> |
| [Props Restoration~11.11.2026~](https://gtaforums.com/topic/1004764-props-restoration/) | Attramet | Restores pre-release, beta and unused props to the map. |
| [Beta-Inspired Bank of Liberty~1.0~](https://gtaforums.com/topic/1002675-interior-mod-beta-inspired-bank-of-liberty/) | Scott1 | Restores the interior of the Bank of Liberty to the state, similar to the one seen in Trailer 1 (mainly, the ceiling has a Dome now). |
| [Artwork Joni~1.0~](https://www.nexusmods.com/gta4/mods/975) | BrynnaDaRosa | Joni's model redone to match her artwork, because the in-game model is hideous. [Characters Fixes textures implemented by Pingwinek1234](https://discord.com/channels/1129805289307242577/1494424154097586206/1541387694398246992). |
| [Dodgy Doc - Higher Quality](https://gtaforums.com/topic/974798-donnits-bakery/) | donnits | Improves the quality of the Dodgy Doc in the Have a Heart mission. [Characters Fixes textures implemented by Pingwinek1234](https://discord.com/channels/1129805289307242577/1494424154097586206/1541456029353508904). |
| [High Quality Pigeons~13.07.2021~](https://www.gtainside.de/gta4/mods/166924-high-quality-pigeons/) | Supreme Dear Leader | Improves the model and texture quality for pigeons. [Textures downscaled by Pingwinek1234](https://discord.com/channels/1129805289307242577/1494424154097586206/1538872350928408737) and rigging fixed by me. |
| [Player Outfit Texture Fixes~27.10.2019~](https://gtaforums.com/topic/925011-player-outfit-texture-fixes) | B Dawg | Fixes green-ish textures on some character models. Including a [patch made by Pingwinek1234](https://discord.com/channels/1129805289307242577/1548364567199875174) that swaps the textures of Black Modo Jacket Map Prop and three button jacket in ebony and [another patch by Pingwinek1234](https://discord.com/channels/1129805289307242577/1494424154097586206/1548369285519507586) that applies the improvements to Characters Fixes |
| [Remove Luis Texture Compression (Greening)~1.5~](https://www.nexusmods.com/gta4/mods/1401?tab=description) | lettersandnumb192, B Dawg | Fixes green-ish texture on Luis' textures. |
| [Story Characters Variety Animations~07.11.2026~](https://www.gtainside.com/gta4/skins/new-look-model/221653-story-characters-variety-animations) | f_y_street_02 | Adds unique animations to story characters so they appear less monotone. Both optional patches applied. |
| [Restored Motorcycle Helmets~1.0~](https://www.nexusmods.com/gta4/mods/1006?file_id=2604) | Attramet | Restores cut motorcycle helmets. [Merged with Project Glass and Characters Fixes by Pingwinek1234](https://discord.com/channels/1129805289307242577/1494424154097586206/1539243333136683099). |
| [Track Jackets Fix~1.1~](https://www.nexusmods.com/gta4/mods/773) | Niikowo | Fixes the shading on track jacket textures to match the green track jacket. |
| [Improved Spyde Jacket~19.12.2025~](https://www.gtainside.com/en/gta4/skins/213587-improved-spyde-jacket/) | Lukakion | Improves the track jacket's model to be higher poly and fixes the normal maps. |
| [Puffer Jacket Logo~1.0~](https://www.nexusmods.com/gta4/mods/542) | erwasabo | Adds the missing logo to one of the Puffer jackets. |
| [No More Hand Seams for Niko~18.11.2023~](https://www.gtainside.com/en/gta4/skins/192418-no-more-hand-seams-for-niko/) | BrynnaDaRosa | Fixes the hand texture seams in Niko's model. Addons used: [TBoGT Niko In-Game Hands Fix](https://discord.com/channels/452421215076876288/461150059552178176/1535212054997241896), [TLAD Niko In-Game Hands Fix](https://discord.com/channels/1129805289307242577/1494424154097586206/1538900507618451587); both by Pingwinek1234 |
| [Johnny's Hand Seams Fix~2.0~](https://www.nexusmods.com/gta4/mods/1315) | nipahtard | Fixes the hand texture seams in Johnny's model. Applied to cutscene model by Pingwinek1234. |
| [Johnny K pants fix~1.2~](https://www.nexusmods.com/gta4/mods/1464) | nipahtard | Fixes the small clipping that happens during jump animation in TLAD. |
| [Ray Boccino Shirt Fix~1.2~](https://www.nexusmods.com/gta4/mods/959) | DeathWrench | Fixes Ray Boccino's poor textures. |
| [Fixed Suit Display in Perseus~07.08.2022~](https://gtaforums.com/topic/984565-iv-fixed-suit-display-in-perseus/) | _ys | Fixes an incorrect suit in Perseus, as you end up buying a different one from the one displayed. |
| [Clothing Props Fix Overhaul~1.1~](https://www.nexusmods.com/gta4/mods/1354) | Pingwinek1234 | Fixes/removes most of the beta leftovers that were hidden in the props and replaces them with the final designs of them. |
| [Schottler Parked Vehicles Fix~01.07.2025~](https://www.moddb.com/mods/schottler-parked-vehicles-fix) | Callistonian | Fixes wrongly parked vehicles in Schottler area. |
| [Plane Flight Path Improvements~10.07.2016~](https://www.gtagaming.com/plane-flight-path-improvements-f33591.html) | C4PT41N BOMB4RD | Makes the plane flight paths more realistic. |
| [IV Bikers in Episodes voice sets fix~01.09.2024~](https://gtaforums.com/topic/992050-iv-bikers-in-episodes-voice-sets-fix/) | B Dawg | Fixes the IV Bikers voicelines in EFLC. |
| [Pistol UV map fix](https://discord.com/channels/452421215076876288/461150059552178176/1561930593766215770) | gooberboiuwu | Fixes the UV map and iron sight on the pistol model. |
| [Liberty Ferry Terminal - Waiting Room Sign Fix](https://gtaforums.com/topic/974798-donnits-bakery/) | donnits | Fixes broken UV map on "Waiting Room" sign texture. |
| [Sugar Chomps - Separate Signs](https://gtaforums.com/topic/974798-donnits-bakery/) | donnits | Edits the UV map on the sign to include an unused texture. |
| [Replaced Esperanto by Roman's Taxi in Cab Depot](https://gtaforums.com/topic/989680-attramets-workshop/) | Attramet | Replaces the Esperanto in Roman's Cab Depot with his own taxis. |
| [Reduced Traffic Screech (Audio Tweak)~14.05.2023~](https://gtaforums.com/topic/990400-reduced-traffic-screech-audio-tweak/) | GladiTek | Changes the pitch of the traffic screech in Algonquin to match the real-life levels you'd usually hear in Times Square. |
| [Stevie Car Theft Photo-Fixes~08.11.2025~](https://www.gtainside.com/en/gta4/mods/212547-stevie-car-theft-photo-fixes/) | AXL163 | Re-does some of Stevie's Car Theft photos to match final/modded look of the game and vehicles. |
| [Stevie Initial SMS Fix](https://discord.com/channels/1129805289307242577/1494424154097586206/1585476756658323506) | Gillian | Fixed the issue where, if the phone is in Sleep Mode when the first Stevie SMS is supposed to come, it'll never come. |
| [Better Tree LODs](https://discord.com/channels/693286101686812722/1551212072711225345/1551212560999522326) | nidzo | Improved tree LOD billboards to be more seamless. |
| [Menu Art Fix](https://drive.google.com/file/d/1g1AtEBNV2ElitGECGBD14Y0EsDN6XXR_/view?usp=drive_link) | _ys | Fixes the lower-resolution backgrounds in EFLC menus. |
| [GTA V's fxdecals](https://gtaforums.com/topic/974798-donnits-bakery/) | donnits | Replaces some decals with faithful higher resolution counterparts from GTA V. |
| [TBoGT timecyc with DoF and Bloom~15.09.2025~](https://gtaforums.com/topic/934545-fusion-fix/page/149/#comment-1072589037) | Magic_Al | Enables DoF and Bloom in TBoGT (which are disabled by Rockstar's design). |
| Increased LODs in `visualSettings.dat` | Gillian | Changes some values of `visualSettings.dat` to use GTA Vs LOD values. |
| [Consistent Pump Shotgun](https://drive.google.com/file/d/1AaYVYhaRVW9pA5dzTcsAEj_EgjeV2ST5/view?usp=sharing) | Haxogone, me, Ash_735 | Slight file shift to use the TLAD's gameplay and prop model for pump shotgun in IV and TBoGT. |
| [Higher Res Radio Logos In-Game](https://gtaforums.com/topic/887527-ash_735s-workshop/?do=findComment&comment=1071559765) and [Higher Res Radio Logos Menu](https://gtaforums.com/topic/887527-ash_735s-workshop/?do=findComment&comment=1071512871) | Ash_735 | Increases the quality of UI radio icons, as they are highly inconsistent with other UI assets in the game. |

### Separate mods { data-search-exclude }

The mods or their specific versions in the following list are present in only one of the archives due to incompatibility with the other version.

=== "Faithful Complete Edition (1.2.0.59)"
    | Mod | Developer(s) | Details |
    | :-: | :----------: | :-----: |
    | [Console Select Menu](https://github.com/gennariarmando/iv-console-select-menu/) | _AG | Replaces the episode selector with a console-like menu which, in my opinion, looks better. <br>==Can be disabled by deleting the `ConsoleSelectMenuIV` files in the :material-folder: `plugins` folder.==</br> |
    | [Proper Cover and Drive-by](https://www.nexusmods.com/gta4/mods/1608?tab=description) | TuckerJones | Allows to aim *before* shooting for drive-by and improves a few cover features to work closer to GTA V without changing the balancing. |
=== "Vanilla+ (1.0.8.0)"
    | Mod | Developer(s) | Details |
    | :-: | :----------: | :-----: |
    | Downgrade to 1.0.8.0 | Gillian (files belong to Rockstar) |  A simple downgrade to 1.0.8.0 without replacing too many files. |
    | [OpenPreCEPatch~1.2.1~](https://github.com/gillian-guide/IV.EFLC.OpenPreCEPatch) | Gillian, Zolika1351 | A continuation of ZolikaPatch, adds a few minor fixes exclusive to PreCE versions and allows to retain CE savefiles and files, as well as support for Steam achievements. |
    | [Liberty Tweaks~1.8beta~](https://gtaforums.com/topic/991160-liberty-tweaks/) | catsmackaroo, ItsClonkAndre and others | Aims to improve various aspects of the game and it's general Quality of Life. Highly configurable. Addon used: [Armored Cops with EFLC heads from Characters Fixes by Pingwinek1234](https://discord.com/channels/1129805289307242577/1494424154097586206/1540680532780916757)<br>==Allows to quicksave using the ++f9++ key and has a lot of various gameplay features - if you're not a fan of the defaults, you can modify things to your taste in :material-file-cog:`LibertyTweaks.ini` located in :material-folder: `IVSDKDotNet\scripts\`==</br> |
    | [BetterRaceIV~1.0~](https://github.com/LotsofEds/BetterRaceIV) | ServalEd | Makes the racing AI opponents better at racing. |
    | [Sensible Rival Cars and No Rubber banding](https://www.nexusmods.com/gta4/mods/1516) | Musclewannabe | Changes rival cars in races to be matching to your car, as well as removing rubberbanding to make it fair |
    | [Drive-By Pre-Aim~1.2~](https://www.nexusmods.com/gta4/mods/1564) | Xatriya, them0rning | Allows to aim *before* shooting for drive-by. |
    | [Project Thunder~2.2.1~](https://gtaforums.com/topic/982902-project-thunder/) | ItsClonkAndre | Improves how thunder appears in-game, with actual lighting and improved atmosphere. Highly configurable. |
    | [VAmbience~1.0~](https://gtaforums.com/topic/981402-vambience/) | ItsClonkAndre | Adds background noise to the game, such as driving and shooting, alike to GTA V. Highly configurable. |
    | [CloudFixIV](https://www.mediafire.com/file/3ywonu77m57wv3z/CloudFixIV+1.1.rar/file) | Chunk | Fixes some issues related to ImGui and cloud rendering. |

---

## Additional Mods { data-search-exclude }

These mods are not included by default, but are easy to install ontop of the archive. Any other mods not mentioned in this list are not supported.

=== "Faithful Complete Edition (1.2.0.59)"
    | Mod | Developer(s) | Details |
    | :-: | :----------: | :-----: |
    | Alternative/vanilla popcycle | Ushan27 | If you don't like the default popcycle (density of vehicles depending on area, weather and time of day), you can try the alternative popcycle from the New game parameters for transport and traffic mod, or remove the modded popcycle altogether.<br>Installation: Rename :material-file:`popcycle.dat_alt` to :material-file:`popcycle.dat` in  :material-folder: ==update/common/data==, replacing the existing one, or remove :material-file:`popcycle.dat` to revert to vanilla state.</br>
    | [Sensible Rival Cars and No Rubber banding](https://www.nexusmods.com/gta4/mods/1516) | Musclewannabe | Changes rival cars in races to be matching to your car, as well as removing rubberbanding to make it fair. Not included due to changing race balancing. |
    | [Proper Grass](https://www.nexusmods.com/gta4/mods/1660) | paulopatine | Fixes up the capacity for procedural grass and props so that it doesn't just disappear over some time of playing. May be included in the archive itself later. |
    | [Liberty Loadout](https://www.nexusmods.com/gta4/mods/1226) | Delusional94 | GTA V-like weapon and radio wheel. |
    | [Liberty Shoulder](https://www.nexusmods.com/gta4/mods/1229) | Delusional94 | Shoulder swapping without any extras. |
    | [Toggleable Gloves](https://www.nexusmods.com/gta4/mods/1576) | StrangeLifeOG | Allows to toggle gloves with a button. Not included due to requiring [ScriptHookDotNet](resources/mod-dependencies.md#scripthookdotnet) which is not included in the modpack. |
    | [Animated Weapons](https://www.nexusmods.com/gta4/mods/641?tab=description) | ImpossibleEchoes, Spartan112 | Adds detailed weapon animations to every animation. Not included by default due to aggressive changes that don't work ideally with other mods, but can absolutely be used if you want to. <br>Installation: Download the :material-file:`WeaponAnimations.asi` from the [latest release](https://github.com/ImpossibleEchoes/WeaponAnimations/releases), put in in the :material-folder: ==plugins== folder, then download the `Animated Weapons 3.0 (Fusion Overloader)` version of the mod from [NexusMods](https://www.nexusmods.com/gta4/mods/641?tab=files) and extract the :material-folder: ==AW3_Fusion_Overload\Weapon Animations 3.0\update== folder into the game folder. Rename :material-folder: ==1Weapon Animations== to ==0 Weapon Animations==.</br> |
    | [Console Visuals Addons](https://gtaforums.com/topic/989098-console-visuals-the-complete-edition) | catsmackaroo and others | This project ports select console visuals to the PC version. |
    | Seasonal events (Snow and Halloween) | ThirteenAG & Fusion Team | To enable or disable the Snow Mode, type `7665550100` on the phone. For Halloween, use `2665550100`. |
    | [Longer Loading Screen](https://www.nexusmods.com/gta4/mods/1394?tab=description) | excinus | Allows to stay on the loading screen longer to enjoy the vibes or something. |
    | [Addons for the Snow Mod](https://drive.google.com/file/d/1xlFkZUTVMfmqO538J4S1EEGQ4tzOrfOC/view?usp=sharing) | Jumbo0, gr8man, Jantsu92, Alisa Bellucci, Flash, Alexkander_, Straysify, gdanbo and ThirteenAG | Parts of [Enhanced Snow Mod](https://www.moddb.com/mods/gta-iv-snow-mod-enhanced), [Snow Mod Reaction Fix](https://www.lcpdfr.com/downloads/gta4mods/scripts/6919-snow-mod-reaction-fix/), [Realistic Snow Sounds](https://www.moddb.com/mods/realistic-snow-sounds/addons/realistic-snow-sounds) and [Project2DFX](https://github.com/gillian-guide/IV.Project2DFX-PreCE/releases/latest) bundled as addons for the above Snow Mode. |
    | [Post-new game Potential Grim files](https://gtaforums.com/topic/945227-iveflc-potential-grim/#comments) | Lord Criminal | If you had already started the game and progressed a fair way, check `Additional options`>`Gang acquaintances` for post-new game files. You have to manually add them with [OpenIV](resources/openiv.md).
    | [HQ Map](https://www.nexusmods.com/gta4/mods/356?tab=description) | Alkimical | A high resolution version of the pause menu map. Should only be used on 1440p and higher resolutions - doesn't look smooth on lower resolutions. |
    | [Correction of physical parameters of transport](https://www.nexusmods.com/gta4/mods/714) | Ushan27 | Modified driving parameters to make driving feel more controllable without changing the system drastically. You can read the details on the page.<br>Installation: Download the main archive, extract the contents in :material-folder: ==update==. Also install :material-folder: ==Compatibility with LibertyCityPlates== from Optional content. |
    | [Solitude](https://www.nexusmods.com/gta4/mods/417) | Chunk | A vanilla+ timecycle mod. |
=== "Vanilla+ (1.0.8.0)"
    | Mod | Developer(s) | Details |
    | :-: | :----------: | :-----: |
    | Liberty Tweaks options | catsmackaroo, ItsClonkAndre and others | Features many options that severely change the gameplay - if you're not a fan of the defaults, or want more of the optional features back to tighten up the difficulty, you can modify things to your taste in :material-file-cog:`LibertyTweaks.ini` located in :material-folder: ==IVSDKDotNet\scripts\\==. The defaults in the archive are tuned for avoiding bugs and retained vanilla difficulty for missions. |
    | Alternative/vanilla popcycle | Ushan27 | If you don't like the default popcycle (density of vehicles depending on area, weather and time of day), you can try the alternative popcycle from the New game parameters for transport and traffic mod, or remove the modded popcycle altogether.<br>Installation: Rename :material-file:`popcycle.dat_alt` to :material-file:`popcycle.dat` in :material-folder: ==update/common/data==, replacing the existing one, or remove :material-file:`popcycle.dat` to revert to vanilla state.</br> |
    | [Proper Grass](https://www.nexusmods.com/gta4/mods/1660) | paulopatine | Fixes up the capacity for procedural grass and props so that it doesn't just disappear over some time of playing. May be included in the archive itself later. |
    | [Toggleable Gloves](https://www.nexusmods.com/gta4/mods/1576) | StrangeLifeOG | Allows to toggle gloves with a button. Not included due to requiring [ScriptHookDotNet](resources/mod-dependencies.md#scripthookdotnet) which is not included in the modpack. |
    | [Animated Weapons](https://www.nexusmods.com/gta4/mods/641?tab=description) | ImpossibleEchoes, Spartan112 | Adds detailed weapon animations to every animation. Not included by default due to aggressive changes that don't work ideally with other mods, but can absolutely be used if you want to. <br>Installation: Download the :material-file:`WeaponAnimations_preCE.asi` from the [latest release](https://github.com/ImpossibleEchoes/WeaponAnimations/releases), put in in the :material-folder: ==plugins== folder, then download the `Animated Weapons 3.0 (Fusion Overloader)` version of the mod from [NexusMods](https://www.nexusmods.com/gta4/mods/641?tab=files) and extract the :material-folder: ==AW3_Fusion_Overload\Weapon Animations 3.0\update== folder into the game folder. Rename :material-folder: ==1Weapon Animations== to ==0 Weapon Animations==.</br>
    | [Console Visuals Addons](https://gtaforums.com/topic/989098-console-visuals-the-complete-edition) | nastyyaboi and others | Collection of ported assets from the console version. |
    | Seasonal events (Snow and Halloween) | ThirteenAG & Fusion Team | To enable or disable the Snow Mode, type `7665550100` on the phone. For Halloween, use `2665550100`. |
    | [Longer Loading Screen](https://www.nexusmods.com/gta4/mods/1394?tab=description) | excinus | Allows to stay on the loading screen longer to enjoy the vibes or something. |
    | [Addons for the Snow Mod](https://drive.google.com/file/d/1xlFkZUTVMfmqO538J4S1EEGQ4tzOrfOC/view?usp=sharing) | Jumbo0, gr8man, Jantsu92, Alisa Bellucci, Flash, Alexkander_, Straysify, gdanbo and ThirteenAG | Parts of [Enhanced Snow Mod](https://www.moddb.com/mods/gta-iv-snow-mod-enhanced), [Snow Mod Reaction Fix](https://www.lcpdfr.com/downloads/gta4mods/scripts/6919-snow-mod-reaction-fix/), [Realistic Snow Sounds](https://www.moddb.com/mods/realistic-snow-sounds/addons/realistic-snow-sounds) and [Project2DFX](https://github.com/gillian-guide/IV.Project2DFX-PreCE/releases/latest) bundled as addons for AssaultKifle47's Snow Mod. |
    | [Post-new game Potential Grim files](https://gtaforums.com/topic/945227-iveflc-potential-grim/#comments) | Lord Criminal | If you had already started the game and progressed a fair way, check `Additional options`>`Gang acquaintances` for post-new game files. You have to manually add them with [OpenIV](resources/openiv.md).
    | [HQ Map](https://www.nexusmods.com/gta4/mods/356?tab=description) | Alkimical | A high resolution version of the pause menu map. Should only be used on 1440p and higher resolutions - doesn't look smooth on lower resolutions. |
    | [Correction of physical parameters of transport](https://www.nexusmods.com/gta4/mods/714) | Ushan27 | Modified driving parameters to make driving feel more controllable without changing the system drastically. You can read the details on the page.<br>Installation: Download the main archive, extract the contents in :material-folder: ==update==. Also install :material-folder: ==Compatibility with LibertyCityPlates== from Optional content. |
    | [Solitude](https://www.nexusmods.com/gta4/mods/417) | Chunk | A vanilla+ timecycle mod.<br>Installation: Locate the :material-folder: ==Fusion overloader install== folder in the archive and extract the :material-folder: ==update== folder from it into the game folder. Apply recommended graphics options.</br> |
    | [IV-Presence](https://gtaforums.com/topic/975850-iv-presence/) | ItsClonkAndre | Adds a Discord Rich Presence (custom activity status).<br>Installation: Open the archive, open the :material-folder: ==For GTA IV 1070 and 1080== folder in it and extract the :fontawesome-solid-gears:`discord-rpc.dll` and :material-file:`IVPresence.asi` files into the game folder. If you have issues, also extract :material-file:`IVPresenceDependenciesChecker.exe` with it's config, launch it and see what dependencies are you lacking.</br> |

---

## Changelog { data-search-exclude }

=== "Faithful Complete Edition (1.2.0.59)"
    !!! info "Latest version"
        - 24.12.2026
            - Updated Various Fixes, Johnny K Eye Color V, LibertyCityPlates, Fusion Rain Droplets, Story Characters Variety Animations and Johnny K pants fix.
            - Removed Miscellaneous LOD Fixes due to being a part of Various Fixes now.
            - Fixed the animation rig in High Quality Pigeons.
    ??? quote "Old changes"
        - 23.11.2026 ([hotfix](https://discord.com/channels/1129805289307242577/1131636134376644759/1574340720993509396))
            - Updated Setup Utility
            - Set FusionFix VehicleBudget a little higher
            - Moved some wrongly placed files
            - Restored the intended Minor Mods package
        - 21.11.2026
            - Updated Fusion Rain Droplets, Better Procedural Grass, Miscellaneous LOD Fixes.
            - Restored higher LODs and TBoGT timecyc with DoF and Bloom from previous versions of the modpack.
            - Removed Sensible Rival Cars and No Rubber banding from this version of the modpack due to rebalancing the game.
            - Replaced Drive-By Pre-Aim with Proper Cover and Drive-By in this version of the modpack.
            - Dashii's updates (Dashii decided to leave the community, so this is the last update from him sadly - the pace of updates will go down to old pace without him again):
                - Updated DLSS-IV, Restored Graffiti, Props Restoration, Johnny's hand seams fix and Restored Peds.
                - Added Statue of Happiness LOD Fix, Fixed License Plate Pack, Turismo With A License Plate.
                - Removed Console Weapon Sounds from Console Visuals.
                - LCP compatibility edit over Fixed License Plate Pack's Turismo edit.
                - Restored Various Fixes' "Fixed misspelled Russian text".
            - Pingwinek1234's updates:
                - Updated New game parameters for transport and traffic.
                - Created compatibility patches for the latest versions of Restored Peds and Johnny's hand seams fix respectively.
                - Fixed pistol model being blank.
                - Fixed Eugene in cutscenes.
        - 02.11.2026 (hotfix)
            - [Hotfix](https://discord.com/channels/1129805289307242577/1131636134376644759/1566949078200352888) includes:
                - Updated Xbox Rain Droplets, DLSS-IV, Console Select Menu (custom build to fix crashes), New game parameters for transport and traffic, Resized Blista Compact, Setup Utility.
                - Added SISCO.
                - Fixed crash related to :material-file:`waveslots.xml`
                - Merged some mods in Minor Mods
                - Fixed Xbox Rain Droplets config
        - 30.10.2026
            - Dashii's updates:
                - Added Johnny's Hand Seams Fix, Clothing Props Fix Overhaul, Drive-By Pre-Aim, Niko's Appearance Overhaul, Redone Fingerless Gloves, Better Tree LODs, DLSS-IV + Better Cables Addon, Eugene Reaper and Triad 1 Fix, Johnny K pants fix, No Way on The Subway Continuity Fix, Miscellaneous LOD Fixes, Pistol UV map fix and Sensible Rival Cars and No Rubber banding.
                - Updated FusionFix, Various Fixes, Xbox Rain Droplets, Johnny K Eye Color V, Remove Luis Texture Compression (Greening), Restored Vegetation, Setup Utility.
                - Corrects the mipmaps for Characters Fixes' EFLC Niko's cutscene hand and in-game hair textures.
                - Restores the alpha maps for Niko's head diffuse textures across the base game and the episodes.
                - Fixed Project Thunder's No Lightning & No Thunder Sounds bug.
            - Pingwinek1234's updates:
                - Moved 'Restored Hove Beach Telegraph Pole and Trees' by Entitled Little Prick to MinorMods.img and removed brook_s.img. (so it won't conflict with Various Fixes)
                - Removed 'Yes Way on The Subway' mod by ServalEd, so it won't conflict with No Way on The Subway Continuity Fix by nipahtard mod.
                - Added Beta Bank of Liberty Compatibility Patch for Eugene Reaper and Triad 1 Fix mod.
                - Optimized Jim Fitzgerald's textures in CharacterFixes.IV.img.
                - Added 'DELAYED_IDE' to gta.dat so it won't break the savegames and stuff.
                - Added Jim Fitzgerald's walkstyle from 'Story Characters Variety Animations' mod by f_y_street_02 to newchar.ide.
        - 15.09.2026
            - Updated Various Fixes, Xbox Rain Droplets, Higher Resolution Miscellaneous Pack
            - Pingwinek1234's updates:
                - Updated Player Outfit Texture Fixes with a few more fixes, and applied the fixes to Characters Fixes
                - Added Remove Luis Texture Compression, Story Characters Variety Animations
        - 24.08.2026 (hotfix)
            - Removed Grass and Procedural Props Fix due to causing crashes; moved to Additional Mods
            - Hotfix by Pingwinek1234:
                - Fixed `player_p` from including things it shouldn't
                - Moved Johnny and Brucie changes to Characters Fixes
                - Added Characters Fixes textures to Artwork Joni and Dodgy Doc Higher Quality mods
                - Minor issue fixes
        - 23.08.2026
            - Updated More Visible Interiors, Higher Resolution Miscellaneous Pack, LibertyCityPlates, New game parameters for transport and traffic, Johnny K Eye Color V, Brucie Kibbutz TBoGT Model for IV
            - Added Grass and Procedural Props Fix, Restored Motorcycle Helmets, Artwork Joni, TBoGT and TLAD Niko In-Game Hands Fix
            - Added Pingwinek1234's updates:
                - Merged Project Glass, Restored Motorcycle Helmets, Character Fixes and Customizable Niko `player_p`
                - Merged `peds.ide` and adjacent files that were missing in my version
                - Optimized High Quality Pigeons textures
                - Fixed `public_2.ide`
            - (thanks to Dashii for collecting some of these updates to make it easier for me)
        - 18.07.2026
            - Updated Liberty City Plates, Restored Graffiti
            - Implemented Pingwinek1234's hotfix:
                - Fixed Ray Boccino lacking a torso (had a good run)
                - Fixed TBoGT Brucie model in IV to actually be used
                - Removed the Billy (prison) model from Potential Grim due to Characters Fixes having a higher quality texture
                - Defragmented Project Glass and Potential Grim
                - Other fixes I'm not aware of
        - 27.06.2026
            - Updated Console Visuals, More Visible Interiors, Project Glass, New game parameters for transport and traffic, Rescaled Blista Compact, Ultimate ASI Loader, Xbox Rain Droplets.
            - Added Ray Boccino Shirt Fix, Johnny K Eye Color V, Mitch The Cop TLAD Model (community addon), Puffer Jacket Logo, Broker Bridge and Electric Wires Appearance Fix, Optimized biker textures for Potential Grim (community addon).
            - Updated Characters Fixes with Pingwinek1234's repackage.
            - Slightly remade some .ide and .dat files to involve more mods.
            - Fixed Clean Getaway - Destination Fix to actually be used.
            - Fixed Fidelity Popcycle to actually be used.
            - Fixed some file inconsistencies.
            - Changed FusionFix defaults to fix reflections.
        - 27.05.2026
            - Updated FusionFix, Restored Pedestrians, Vehicle Pack, LibertyCityPlates, New game parameters for transport and traffic, Xbox Rain Droplets, Props Restoration.
            - Replaced Restored Trees Position with Restored Vegetation.
            - Added Restored Graffiti.
            - Built Console Select Menu with the new libs, hopefully resolves some issues.
            - Removed Luis' Helmet Reflections Fix, Luis' Bag Texture Fix, Johnny's Shoe Texture Fix due to an identical fix being present in FusionFix.
        - 13.01.2026
            - Updated Xbox Rain Droplets, Project Glass, Setup Utility.
            - Added New game parameters for transport and traffic, Track Jackets Fix, No More Hand Seams for Niko, Clean Getaway - Destination Fix, Stevie Car Theft Photo-Fixes, Props Restoration, Improved Spyde Jacket, LibertyCityPlates, Escuela of the Sleep.
            - Disabled Potential Grim in EFLC by default (files are still present if you wish to enable it back, it's just turned off).
            - Removed all GTA V-like `visualSettings.dat` changes except for LODs. Bright headlights and taillights look broken with FusionFix's tonemapping.
        - 27.10.2025
            - Updated FusionFix, Various Fixes, Restored Trees Position, Xbox Rain Droplets.
            - Reinstalled More Visible Interiors to fix compatibility issues.
            - Fixed GTA V-like `visualSettings.dat` and TBoGT timecyc with DoF and Bloom not being applied in previous version.
            - Removed Panoramic Towers LOD Fix due to it's inclusion in Various Fixes.
        - 05.10.2025
            - Updated FusionFix, Xbox Rain Droplets.
            - Fixed mod priority between FusionFix and Various Fixes.
        - 20.09.2025
            - **Game installation is now portable - savefiles and settings are located in the game folder.**
            - Updated FusionFix, Various Fixes, Console Visuals.
            - Added TBoGT timecyc with DoF and Bloom.
            - Restored Console Vegetation to the modpack as I have changed my mind - it looks better.
            - Disabled Turn Indicators by default as I personally think they don't quite feel fitting.
        - 13.09.2025
            - Updated FusionFix, Xbox Rain Droplets.
            - Added Beta-Inspired Bank of Liberty, Schottler Parked Vehicles Fix, TBoGT Blade Fix, Plane Flight Path Improvements.
            - Removed individual Project2DFX installation due to it's integration into FusionFix.
            - Removed Console Vegetation (I use PC lighting anyway).
            - Fixed crashing on the `Frosting on the Cake` mission.
        - 09.07.2025
            - Updated Restored Pedestrians, Project2DFX, Setup Utility.
            - Added EFLC Vehicle Addon Pack For GTA IV (addons only), Yes Way On The Subway.
            - Reverted custom Vehicle Pack changes, changed vehicle budget.
            - Fixed the broken window curtains.
            - Fixed the broken accessories textures on Luis.
        - Hotfix 1:
            - Fixed crash on launch (restore vanilla vehicles.ide and only change the Infernus line).
            - Reverted GTA V-like `visualSettings.dat` behaviour of removing traffic lights illuminating the pavement.
        - Hotfix 2:
            - Fixed being unable to hit peds (remove `pedpersonality.dat` from `update/common/data` and `update/TLAD/common/data`).
            - Removed `move_rifle.wad` from `TBoGT.FusionFix.img` to fix Luis' feet not making sound when sprinting with a rifle (thanks to Haxogone for figuring this out).
        - Hotfix 3:
            - Fixed some cases of save corruption and crashes in random missions (remove `IG_Eugene` and `IG_Triad2` from `update/common/data/peds.ide`).
        - 26.05.2025
            - Updated Radio Restoration, Project Glass, Xbox Rain Droplets, Ultimate ASI Loader, Setup Utility.
            - Added Console Vegetation.
            - Attempted to alleviate memory issues (reduced Vehicle Pack's texture resolutions by half, adjusted vehicle budget, removed increased ped budget).
        - 26.01.2025
            - Updated Restored Pedestrians, Ultimate ASI Loader, Setup Utility.
            - Added Potential Grim (may or may not be unstable idk).
            - Restored updated Luis model in IV.
        - 13.01.2025 (hotfix)
            - Updated Setup Utility.
            - Fixed Mallorie. Poor girl.
        - 30.12.2024
            - Updated FusionFix, Trilogy Characters Fixes, Console Visuals, Higher Resolution Misc Pack, Project Glass, Project2DFX, Xbox Rain Droplets.
            - Merged `peds.ide` properly with files from Various Fixes, Trilogy Characters Fixes and Player Outfit Texture Fixes.
            - Removed some fixed cutscene models from Trilogy Characters Fixes due to having broken hair.
        - 13.11.2024:
            - Updated FusionFix, Various Fixes, Restored Pedestrians, Project Glass, Xbox Rain Droplets.
            - Added GTA V-like `visualSettings.dat` (with custom adjustments).
            - Removed HD HUD due to causing crash issues.
            - Removed Console Clothing cuz I can't be bothered to figure the priority out.
        - 25.09.2024:
            - Updated FusionFix, Various Fixes.
            - Fixed broken HUD elements.
            - Fixed Niko's hair.
            - Remade the pistol sight.
        - 17.09.2024:
            - Updated FusionFix, Radio Downgrader, Restored Pedestrians.
            - Actually include Various Pedestrian Actions this time, lol.
            - Returned Improved Animations Pack.
            - Removed Console Weapon Animations.
            - Temporarily removed UHD Vanilla Map and Radar until crash issues are resolved.
            - Fixed the crash in Marta Full of Grace mission (TLAD).
            - Fixed the broken cop models in EFLC.
        - 07.09.2024:
            - Updated FusionFix.
            - Added Bullet Penetration - Minimal Edition.
            - Fixed a crash in TLAD whenever passing by Roman's taxi depot.
            - Fixed Console Clothing.
        - 01.09.2024:
            - Updated FusionFix, Various Fixes (should've fixed some issues).
        - 24.08.2024:
            - Updated FusionFix.
            - Fixed missing Mallorie's body in the "Luck of the Irish" mission.
            - Added the pump shotgun gameplay and prop model from TLAD to IV and TBoGT.
        - 23.08.2024:
            - Updated FusionFix.
            - Added HD HUD and Reticle, `cargrp` fixes from RecklessGlue540.
            - Removed post-cut radio, Fixed Carwash Price Text (due to causing crashes).
        - 15.08.2024:
            - Updated Radio Downgrader, FusionFix, Various Fixes (manually built using the repository's files), Console Visuals, Characters Fixes, Project Glass, Vehicle Pack, Xbox Rain Droplets, Project2DFX and Setup Utility.
            - Added Fidelity Popcycle, UHD Vanilla Map and Radar, Replaced Esperanto by Roman's Taxi in Cab Depot, Fixed Pedestrian Reactions, Fixed Carwash Price Text, donnits' GTA V fxdecals.
            - Removed Improved Animations Pack, IV Fixes and Improvements, GTA Online QUB3D Background and Fixed LCPD Buffalo.
            - Fully repacked the :material-folder: ==update== folder to avoid redundancies and leftover files.
        - 09.03.2024:
            - Updated More Visible Interiors, Xbox Rain Droplets.
            - *Actually* fixed Three Leaf Clover for once.
        - 07.03.2024:
            - Updated FusionFix, Console Visuals, Higher Resolution Misc Pack.
        - 28.01.2024:
            - Updated FusionFix.
        - 14.01.2024:
            - Updated FusionFix.
        - 13.01.2024:
            - Updated FusionFix.
            - Fixed weapon animation issues.
            - Fixed broken head wearables in base IV.
            - Removed more duplicate files from Minor Mods.
        - 04.01.2024:
            - Updated Radio Downgrader, FusionFix, Project2DFX, Xbox Rain Droplets, Various Fixes, More Visible Interiors, Restored Trees Position.
            - Repackaged most mods - should solve a few issues and make less unnecessary changes.
            - Removed Improved Weapon Spec in favor of Higher Resolution Miscellaneous Pack.
            - Added Restored Pedestrians, Various Pedestrians Actions.
        - 18.12.2023:
            - Updated FusionFix.
            - Removed Vanilla Road Texture Enhancement by DayL.
            - Removed Xbox One/Series S+X Buttons (in favor of FusionFix's implementation).
        - 12.12.2023 (hotfix):
            - Fixed TBoGT crash on load.
                - Manual steps: add `DISABLE_FILE common:/data/newchar.ide` to :material-folder: ==/update/TBoGT/:material-file:`content.dat`==
        - 10.12.2023:
            - Updated FusionFix.
            - Fixed the missing NPC in Three Leaf Clover mission.
        - 27.11.2023:
            - Updated FusionFix, Various Fixes and Console Visuals.
        - 01.11.2023:
            - Updated FusionFix.
            - Added Higher Resolution Miscellaneous Pack.
            - Removed some Console Visuals addons, moved to Additional Mods.
        - 21.09.2023:
            - Updated Various Fixes.
            - Replaced Setup Utility with the rewritten one.
        - 15.09.2023:
            - Updated FusionFix, Radio Downgrader (this reduces the archive size a lot), Setup Utility.
            - Added IV Bikers in Episodes voice sets fix.
        - 08.09.2023:
            - Updated Various Fixes.
            - Added missing files that were missing for reasons we'll never know.
        - 07.09.2023:
            - Updated FusionFix.
            - Added Reduced Traffic Screech and High Quality Pigeons.
        - 06.09.2023:
            - Updated FusionFix - with it, Shader Fixes.
            - Included Setup Utility.
            - Removed Traffic Cops in the Toolbooths - FusionFix now includes it.
            - Removed DXVK, you can now install it automatically via :material-file-download:`GTAIVSetupUtility.exe`.
        - 28.08.2023:
            - Fixed Dodgy Doc HQ mod to actually be used.
            - Added `dxvk.gplAsyncCache = true` to :material-file-cog:`dxvk.conf`.
        - 26.08.2023:
            - Updated Project Glass.
            - Added community's fixes to Various Fixes.
            - Returned more up-to-date Shader Fixes files, as I accidentally overwrote them last update.
        - 22.08.2023:
            - Updated FusionFix, Xbox One/Series S+X Buttons.
            - Added Menu Art Fix.
        - 18.08.2023:
            - Updated Various Fixes files.
            - Fixed a model issue with Angels of Death's clubhouse in TLAD.
        - 17.08.2023:
            - Updated Project Glass.
            - Added More Visible Interiors.
            - Slightly tweaked configuration files.
        - 12.08.2023:
            - Fixed known crash and softlock issues in TLAD and TBoGT.
            - Restored TBoGT menu soundtrack.
        - 11.08.2023:
            - Updated Shader Fixes (manually built).
            - Slightly tweaked vehicle budget.
            - Changed Niko's hair files to fix the visual issues.
        - 10.08.2023:
            - Updated Project Glass.
        - 07.08.2023:
            - Updated FusionFix.
        - 03.08.2023:
            - Added Restored Trees Position.
        - 02.08.2023:
            - Updated FusionFix, Trilogy Characters Fixes, Console Visuals.
        - 25.07.2023:
            - Updated Fix Collection.
            - Minor .ini tweaks.
        - 23.07.2023:
            - Added Road Texture Enhancement, Project Glass(+lighthing for bus stops), Dodgy Doc - Higher Quality, Rescaled Blista Compact, Player Outfit Texture Fixes, LCPD Buffalo Fix, Luis' Helmet Reflections Fix, Luis' Bag Texture Fix, Johnny's Shoe Texture Fix, Fixed Suit Display and borrowed a few fixes from Responsive Plus.
            - Fixed priority for mods.
            - Repackage mods to reduce folder bloat.
        - 20.07.2023:
            - Updated FusionFix.
            - Changed dxvk to dxvk-gplasync.
        - 19.07.2023:
            - Updated FusionFix and Shader Fixes.
            - Added the Radio Downgrader, GTA Online QUB3D Background, Traffic Cops in the Toolbooths, Xbox Rain Droplets, Fixed Pistol Sights.
            - Added Dualsense buttons to optionals.
            - Removed Pedestrians with Unused Clothing Restored and Varied Alderney State Trooper Ped due to potential incompatibilities.
        - 13.07.2023:
            - Fixed disappearing assets in Roman's taxi office.
            - Changed FPS limit in cutscenes to 32.
        - 12.07.2023:
            - Added (newer) IV Fixes and Improvements, Liberty Ferry Terminal - Waiting Room Sign Fix, Sugar Chomps - Separate Signs, Pedestrians with Unused Clothes Restored, Varied Alderney State Trooper Ped, Higher Res Radio Logos, Improved Weapon Spec.
            - Removed TBoGT Texture Quality Fix as Various Fixes already contains the fix.
        - 10.07.2023:
            - Changed Niko's hair file, now has no visual problems.
        - 09.07.2023:
            - Removed IV Fixes and Improvements.
            - Added Various Fixes.
        - 08.07.2023:
            - Updated FusionFix, Shader Fixes.
            - Changed DXVK config.
            - Removed dxgi.dll.
            - Repacked some mods.
        - 02.07.2023:
            - Repacked mods in a more convenient format.
        - 01.07.2023:
            - Updated Shader Fixes.
            - Repacked some old mods for Fusion Overloader.
        - 30.06.2023:
            - Updated mods.
        - 27.06.2023:
            - Updated mods.
        - 26.06.2023:
            - Created the archive.
=== "Vanilla+ (1.0.8.0)"
    !!! info "Latest version"
        - 24.12.2026
            - Updated Various Fixes, Johnny K Eye Color V, LibertyCityPlates, Fusion Rain Droplets, Story Characters Variety Animations, Johnny K pants fix and Liberty Tweaks.
            - Removed Miscellaneous LOD Fixes due to being a part of Various Fixes now.
            - Fixed the animation rig in High Quality Pigeons.
    ??? quote "Old changes"
        - 23.11.2026 ([hotfix](https://discord.com/channels/1129805289307242577/1131636134376644759/1574340720993509396))
            - Updated Setup Utility and OpenPreCEPatch (fixes an issue in Clean Getaway and more missions)
            - Set FusionFix VehicleBudget a little higher
            - Changed Liberty Tweaks' config
            - Moved some wrongly placed files
            - Restored the intended Minor Mods package
        - 21.11.2026
            - Updated LibertyTweaks, Fusion Rain Droplets, Better Procedural Grass, Miscellaneous LOD Fixes, OpenPreCEPatch.
            - Restored higher LODs and TBoGT timecyc with DoF and Bloom from previous versions of the modpack.
            - Dashii's updates (Dashii decided to leave the community, so this is the last update from him sadly - the pace of updates will go down to old pace without him again):
                - Updated DLSS-IV, Restored Graffiti, Props Restoration, Johnny's hand seams fix, Better Procedural Grass and Restored Peds.
                - Added Statue of Happiness LOD Fix, Fixed License Plate Pack, Turismo With A License Plate.
                - Removed Console Weapon Sounds from Console Visuals.
                - LCP compatibility edit over Fixed License Plate Pack's Turismo edit.
                - Restored Various Fixes' "Fixed misspelled Russian text".
            - Pingwinek1234's updates:
                - Updated New game parameters for transport and traffic.
                - Created compatibility patches for the latest versions of Restored Peds and Johnny's hand seams fix respectively.
                - Fixed pistol model being blank.
                - Fixed Eugene in cutscenes.
        - 02.11.2026 (hotfix)
            - [Hotfix](https://discord.com/channels/1129805289307242577/1131636134376644759/1566949078200352888) includes:
                - Updated Xbox Rain Droplets, DLSS-IV, New game parameters for transport and traffic, Resized Blista Compact, Setup Utility.
                - Added SISCO.
                - Fixed crash related to :material-file:`waveslots.xml`.
                - Merged some mods in Minor Mods.
                - Fixed Xbox Rain Droplets config.
        - 30.10.2026
            - Dashii's updates:
                - Added Johnny's Hand Seams Fix, Clothing Props Fix Overhaul, Drive-By Pre-Aim, Niko's Appearance Overhaul, Redone Fingerless Gloves, Better Tree LODs, DLSS-IV + Better Cables Addon, Eugene Reaper and Triad 1 Fix, Johnny K pants fix, No Way on The Subway Continuity Fix, Miscellaneous LOD Fixes, Pistol UV map fix and Sensible Rival Cars and No Rubber banding.
                - Updated FusionFix, Various Fixes, Liberty Tweaks, Xbox Rain Droplets, OpenPreCEPatch, Johnny K Eye Color V, Remove Luis Texture Compression (Greening), Restored Vegetation, Setup Utility.
                - Corrects the mipmaps for Characters Fixes' EFLC Niko's cutscene hand and in-game hair textures.
                - Restores the alpha maps for Niko's head diffuse textures across the base game and the episodes.
            - Pingwinek1234's updates:
                - Moved 'Restored Hove Beach Telegraph Pole and Trees' by Entitled Little Prick to MinorMods.img and removed brook_s.img. (so it won't conflict with Various Fixes)
                - Removed 'Yes Way on The Subway' mod by ServalEd, so it won't conflict with No Way on The Subway Continuity Fix by nipahtard mod.
                - Added Beta Bank of Liberty Compatibility Patch for Eugene Reaper and Triad 1 Fix mod.
                - Optimized Jim Fitzgerald's textures in CharacterFixes.IV.img.
                - Added 'DELAYED_IDE' to gta.dat so it won't break the savegames and stuff.
                - Added Jim Fitzgerald's walkstyle from 'Story Characters Variety Animations' mod by f_y_street_02 to newchar.ide.
         - 15.09.2026
            - Updated Various Fixes, Xbox Rain Droplets, Higher Resolution Miscellaneous Pack, Liberty Tweaks
            - Disabled Street Racing in Liberty Tweaks due to spawning random cars on the street
            - Pingwinek1234's updates:
                - Updated Player Outfit Texture Fixes with a few more fixes, and applied the fixes to Characters Fixes
                - Added Remove Luis Texture Compression, Story Characters Variety Animations
        - 24.08.2026 (hotfix)
            - Removed Grass and Procedural Props Fix due to causing crashes; moved to Additional Mods
            - Hotfix by Pingwinek1234:
                - Fixed `player_p` from including things it shouldn't
                - Moved Johnny and Brucie changes to Characters Fixes
                - Added Characters Fixes textures to Artwork Joni and Dodgy Doc Higher Quality mods
                - Minor issue fixes
        - 23.08.2026
            - Updated Liberty Tweaks, More Visible Interiors, Higher Resolution Miscellaneous Pack, LibertyCityPlates, New game parameters for transport and traffic, Johnny K Eye Color V, Brucie Kibbutz TBoGT Model for IV
            - Added Grass and Procedural Props Fix, Restored Motorcycle Helmets, Artwork Joni, TBoGT and TLAD Niko In-Game Hands Fix, CloudFixIV
            - Added Pingwinek1234's updates:
                - Merged Project Glass, Restored Motorcycle Helmets, Character Fixes and Customizable Niko `player_p`
                - Merged `peds.ide` and adjacent files that were missing in my version
                - Optimized High Quality Pigeons textures
                - Fixed `public_2.ide`
            - Re-enabled some Liberty Tweaks settings that should, allegedly, not cause issues anymore.
            - (thanks to Dashii for collecting some of these updates to make it easier for me)
        - 18.07.2026
            - Updated Liberty City Plates, Restored Graffiti
            - Implemented Pingwinek1234's hotfix:
                - Fixed Ray Boccino lacking a torso (had a good run)
                - Fixed TBoGT Brucie model in IV to actually be used
                - Removed the Billy (prison) model from Potential Grim due to Characters Fixes having a higher quality texture
                - Defragmented Project Glass and Potential Grim
                - Other fixes I'm not aware of
        - 27.06.2026
            - Updated Console Visuals, More Visible Interiors, Project Glass, New game parameters for transport and traffic, Rescaled Blista Compact, Ultimate ASI Loader, Xbox Rain Droplets, Liberty Tweaks.
            - Added Ray Boccino Shirt Fix, Johnny K Eye Color V (community addon), Mitch The Cop TLAD Model (community addon), Brucie Kibbutz TBoGT Model for IV (community addon) Puffer Jacket Logo, Broker Bridge and Electric Wires Appearance Fix, Optimized biker textures for Potential Grim (community addon).
            - Updated Characters Fixes with Pingwinek1234's repackage.
            - Slightly remade some .ide and .dat files to involve more mods.
            - Fixed Clean Getaway - Destination Fix to actually be used.
            - Fixed Fidelity Popcycle to actually be used.
            - Disabled conflicting Liberty Tweaks options by default (Vehicle Tilt & Rotation, Personal Vehicles - Basic Vehicles, Reckless Drivers, Extended Weapon Pool).
            - Fixed some file inconsistencies.
            - Changed FusionFix defaults to fix reflections and always run.
        - 27.05.2026
            - Updated FusionFix, Restored Pedestrians, Vehicle Pack, LibertyCityPlates, New game parameters for transport and traffic, Xbox Rain Droplets, Props Restoration.
            - Replaced Restored Trees Position with Restored Vegetation.
            - Added Restored Graffiti.
            - Removed Luis' Helmet Reflections Fix, Luis' Bag Texture Fix, Johnny's Shoe Texture Fix, Ultimate Train Swerving Fix due to an identical fix being present in FusionFix.
        - 13.01.2026
            - Updated Xbox Rain Droplets, Project Glass, Liberty Tweaks, Setup Utility.
            - Added New game parameters for transport and traffic, Track Jackets Fix, No More Hand Seams for Niko, Clean Getaway - Destination Fix, Stevie Car Theft Photo-Fixes, Props Restoration, Improved Spyde Jacket, LibertyCityPlates, Escuela of the Sleep.
            - Disabled Potential Grim in EFLC by default (files are still present if you wish to enable it back, it's just turned off).
            - Removed all GTA V-like `visualSettings.dat` changes except for LODs. Bright headlights and taillights look broken with FusionFix's tonemapping.
        - 27.10.2025
            - Updated FusionFix, Various Fixes, Restored Trees Position, Xbox Rain Droplets, Liberty Tweaks.
            - Reinstalled More Visible Interiors to fix compatibility issues.
            - Fixed GTA V-like `visualSettings.dat` and TBoGT timecyc with DoF and Bloom not being applied in previous version.
            - Removed Panoramic Towers LOD Fix due to it's inclusion in Various Fixes.
            - Added localization files from 1.0.8.0 to remove Social Club-related text.
        - 05.10.2025
            - Updated FusionFix, Xbox Rain Droplets, Liberty Tweaks (beta, however, so expect issues), Project Thunder.
            - Re-added Ultimate Train Swerving Fix due to updating IVSDKDotNet.
            - Added BetterRaceIV.
            - Fixed mod priority between FusionFix and Various Fixes.
            - Personal Vehicles re-enabled as the new version of Liberty Tweaks should have the issues fixed - but don't rely too much on it.
        - 20.09.2025
             - **Game installation is now portable - savefiles and settings are located in the game folder.**
            - Updated FusionFix, Various Fixes, Console Visuals.
            - Added TBoGT timecyc with DoF and Bloom.
            - Restored Console Vegetation to the modpack as I have changed my mind - it looks better.
            - Disabled Turn Indicators by default as I personally think they don't quite feel fitting.
            - Re-adjusted ZolikaPatch and Liberty Tweaks configs to alleviate some issues.
            - Disabled Personal Vehicles due to the issues the current version of the feature causes. May re-enable later.
            - Removed Ultimate Train Swerving Fix as, as of current setup in the modpack, it's highly unstable.
        - 13.09.2025
            - Updated FusionFix, Xbox Rain Droplets.
            - Added Beta-Inspired Bank of Liberty, Schottler Parked Vehicles Fix, TBoGT Blade Fix, Plane Flight Path Improvements, Ultimate Train Swerving Fix.
            - Removed individual Project2DFX installation due to it's integration into FusionFix.
            - Removed Console Vegetation (I use PC lighting anyway).
            - Fixed crashing on the `Frosting on the Cake` mission.
        - 09.07.2025
            - Updated Restored Pedestrians, Setup Utility.
            - Added EFLC Vehicle Addon Pack For GTA IV (addons only), Yes Way On The Subway.
            - Reverted Liberty Tweaks to 1.6 for stability reasons.
            - Removed TimeLoopFix due to the presence of the same fix in Liberty Tweaks.
            - Reverted custom Vehicle Pack changes, changed vehicle budget.
            - Fixed the broken window curtains.
            - Fixed the broken accessories textures on Luis.
        - Hotfix 1:
            - Fixed crash on launch (restore vanilla vehicles.ide and only change the Infernus line).
            - Reverted GTA V-like visualSettings.dat behaviour of removing traffic lights illuminating the pavement.
        - Hotfix 2:
            - Fixed being unable to hit peds (remove `pedpersonality.ide` from `update/common/data` and `update/TLAD/common/data`).
            - Removed `move_rifle.wad` from `TBoGT.FusionFix.img` to fix Luis' feet not making sound when sprinting with a rifle (thanks to Haxogone for figuring this out).
        - Hotfix 3:
            - Fixed bike deliveries arriving with broken bikes in TLAD (added bikes to excluded vehicles for Improved Crashes in Liberty Tweaks).
        - Hotfix 4:
            - Fixed some cases of save corruption and crashes in random missions (remove `IG_Eugene` and `IG_Triad2` from `update/common/data/peds.ide`).
        - 26.05.2025
            - Updated Radio Restoration, Project Glass, Xbox Rain Droplets, Liberty Tweaks, Ultimate ASI Loader, Setup Utility.
            - Added TimeLoopFixIV, Console Vegetation.
            - Attempted to alleviate memory issues (reduced Vehicle Pack's texture resolutions by half, adjusted vehicle budget, removed increased ped budget).
        - 26.01.2025
            - Updated Restored Pedestrians, Liberty Tweaks, Ultimate ASI Loader, Setup Utility.
            - Added Potential Grim (may or may not be unstable idk).
            - Restored updated Luis model in IV.
        - 13.01.2025 (hotfix)
            - Updated Liberty Tweaks and Setup Utility.
            - Fixed Mallorie. Poor girl.
        - 31.12.2024 (hotfix)
            - Updated IV-SDK .NET and Liberty Tweaks.
            - Removed leftover Console Visuals files.
        - 30.12.2024
            - Updated FusionFix, Trilogy Characters Fixes, Console Visuals, Higher Resolution Misc Pack, Project Glass, Project2DFX, Xbox Rain Droplets, Liberty Tweaks.
            - Merged `peds.ide` properly with files from Various Fixes, Trilogy Characters Fixes and Player Outfit Texture Fixes.
            - Removed some fixed cutscene models from Trilogy Characters Fixes due to having broken hair.
        - 13.11.2024:
            - Updated FusionFix, Various Fixes, Restored Pedestrians, Project Glass, Xbox Rain Droplets, Liberty Tweaks, Project Thunder.
            - Re-added Project2DFX.
            - Added GTA V-like `visualSettings.dat` (with custom adjustments).
            - Removed HD HUD due to causing crash issues.
            - Removed Console Clothing cuz I can't be bothered to figure the priority out.
        - 25.09.2024:
            - Updated FusionFix, Various Fixes, Liberty Tweaks.
            - Fixed broken HUD elements.
            - Fixed Niko's hair.
            - Remade the pistol sight.
        - 17.09.2024:
            - Updated FusionFix, Radio Downgrader, Restored Pedestrians, Liberty Tweaks.
            - Actually include Various Pedestrian Actions this time, lol.
            - Returned Improved Animations Pack.
            - Removed Console Weapon Animations.
            - Temporarily removed UHD Vanilla Map and Radar until crash issues are resolved.
            - Fixed the crash in Marta Full of Grace mission (TLAD).
            - Fixed the broken cop models in EFLC.
        - 07.09.2024:
            - Updated FusionFix, Liberty Tweaks.
            - Added Bullet Penetration - Minimal Edition.
            - Fixed a crash in TLAD whenever passing by Roman's taxi depot.
            - Fixed Console Clothing.
        - 01.09.2024:
            - Updated FusionFix, Various Fixes (should've fixed some issues).
            - Temporarily removed :material-file:`hud.txd` due to game-breaking issues. Weird.
        - 24.08.2024:
            - Updated FusionFix.
            - Fixed missing Mallorie's body in the "Luck of the Irish" mission.
            - Added the pump shotgun gameplay and prop model from TLAD to IV and TBoGT.
        - 23.08.2024:
            - Updated FusionFix, Liberty Tweaks.
            - Added HD HUD and Reticle, `cargrp` fixes from RecklessGlue540.
            - Removed post-cut radio, Fixed Carwash Price Text (due to causing crashes).
        - 15.08.2024:
            - Updated Radio Downgrader, FusionFix, Various Fixes (manually built using the repository's files), Console Visuals, Characters Fixes, Project Glass, Vehicle Pack, Liberty Tweaks, Project Thunder and Setup Utility.
            - Added Fidelity Popcycle, UHD Vanilla Map and Radar, Replaced Esperanto by Roman's Taxi in Cab Depot, Fixed Pedestrian Reactions, Fixed Carwash Price Text, donnits' GTA V fxdecals.
            - Removed Improved Animations Pack, IV Fixes and Improvements, GTA Online QUB3D Background and Fixed LCPD Buffalo.
            - Fully repacked the :material-folder: ==update== folder to avoid redundancies and leftover files.
        - 21.05.2024:
            - Reuploaded the archive to Mediafire because Google is a bitch.
            - Updated IVSDKDotNet and Liberty Tweaks (slightly reconfigured it aswell).
        - 09.03.2024:
            - Updated More Visible Interiors, Liberty Tweaks (fixes crashes when entering/exiting a vehicle).
            - Removed Project2DFX due to breaking with fixed coronas on 1.0.8.0.
            - *Actually* fixed Three Leaf Clover for once.
            - Fixed the issue where the game wouldn't launch.
        - 07.03.2024:
            - Updated FusionFix, Liberty Tweaks, Console Visuals, Higher Resolution Misc Pack.
        - 28.01.2024:
            - Updated FusionFix.
        - 14.01.2024:
            - Updated FusionFix.
        - 13.01.2024:
            - Updated FusionFix.
            - Fixed weapon animation issues.
            - Fixed broken head wearables in base IV.
            - Removed more duplicate files from Minor Mods.
            - Disabled more problematic ZolikaPatch options.
        - 04.01.2024:
            - Updated Radio Downgrader, FusionFix, Various Fixes, More Visible Interiors, Restored Trees Position, Restored Pedestrians, Various Pedestrians Actions.
            - Repackaged most mods - should solve a few issues and make less unnecessary changes.
            - Retired IV Tweaker in favor of Fusion Overloader - one less injectable is, imo, better for the stability.
            - Removed Improved Weapon Spec in favor of Higher Resolution Miscellaneous Pack.
        - 22.12.2023:
            - Updated IVSDK .NET, Clonk's Coding Library and Liberty Tweaks. Should probably result in better stability and less issues with Liberty Tweaks.
        - 18.12.2023:
            - Updated FusionFix.
            - Disabled Vanilla Road Texture Enhancement by DayL.
            - Removed Dualshock, Dualsense and Xbox One/Series S+X Buttons mods in favor of FusionFix's implementation.
        - 12.12.2023:
            - Attempt to fix Three Leaf Clover issues again. Not a hotfix because I apparently was missing Characters Fixes files.
        - 10.12.2023:
            - Updated FusionFix.
            - Fixed the missing NPC in Three Leaf Clover mission.
        - 27.11.2023:
            - Updated FusionFix, Various Fixes and Console Visuals.
        - 03.11.2023:
            - Fixed an issue with downgrading
            - Fixed incorrect folder name.
            - Disabled the incompatible and redundant options from :material-file-cog:`ZolikaPatch.ini`.
        - 01.11.2023:
            - Updated FusionFix.
            - Added Higher Resolution Miscellaneous Pack.
            - Removed some Console Visuals addons, moved to Additional Mods.
            - Removed Extra Options due to incompatibility with FusionFix 2.0.
        - 04.10.2023 (hotfix):
            - Fixed an issue with downgrading that resulted in corruption of game settings.
        - 27.09.2023:
            - Updated Setup Utility, ZolikaPatch, IV Tweaker, Liberty Tweaks.
            - Added Extra Options.
        - 21.09.2023:
            - Updated Various Fixes.
            - Replaced Setup Utility with the rewritten one.
        - 16.09.2023 (hotfix):
            - Removed the :material-file:`IVMenuAPI.asi` that was bundled accidentally.
        - 15.09.2023:
            - Updated FusionFix, ZolikaPatch, IV Tweaker, IV Fixes and Improvements, Liberty Tweaks, Radio Downgrader (this reduces the archive size a lot), Setup Utility.
            - Added IV Bikers in Episodes voice sets fix.
        - 08.09.2023:
            - Updated Various Fixes (should fix savefile damage).
            - Added VAmbience.
        - 07.09.2023:
            - Updated FusionFix.
            - Added Reduced Traffic Screech and High Quality Pigeons.
        - 06.09.2023:
            - Updated ZolikaPatch, FusionFix.
            - Included Setup Utility.
            - Removed Traffic Cops in the Toolbooths - FusionFix now includes it.
            - Removed DXVK and commandline.txt, you can now install them automatically via :material-file-download:`GTAIVSetupUtility.exe`.
        - 28.08.2023:
            - Fixed the infinite loading on Three Leaf Clover mission (needs a better solution - at the moment, there's a missing NPC model in the cutscene due to this).
            - Fixed Dodgy Doc HQ mod to actually be used.
            - Added `dxvk.gplAsyncCache = true` to :material-file-cog:`dxvk.conf`.
            - Removed Better Wardrobes.
        - 26.08.2023:
            - Updated FusionFix, Project Glass, Xbox One/Series S+X Buttons.
            - Added Menu Art Fix.
            - Repacked Various Fixes, aswell as adding community's fixes to it.
        - 18.08.2023:
            - Updated Various Fixes.
            - Fixed a model issue with Angels of Death's clubhouse in TLAD.
        - 17.08.2023:
            - Updated Project Glass.
            - Added More Visible Interiors.
            - Slightly tweaked configuration files.
        - 12.08.2023:
            - Fixed known crash and softlock issues in TLAD and TBoGT.
            - Restored TBoGT menu soundtrack.
        - 11.08.2023:
            - Updated FusionFix, Shader Fixes (manually built).
            - Fixed crash issues (IV Tweaker from up-to-date downgrader was not up-to-date).
            - Slightly tweaked vehicle budget.
            - Changed Niko's hair files to fix the visual issues.
        - 10.08.2023:
            - Updated the Downgrader, ZolikaPatch and Project Glass.
        - 07.08.2023:
            - Updated FusionFix.
        - 03.08.2023:
            - Updated Console Visuals.
            - Added Restored Trees Position.
            - Rearranged some files to avoid incompatibility issues.
        - 02.08.2023:
            - Updated FusionFix, Trilogy Characters Fixes - also repacked it slightly.
        - 25.07.2023:
            - Updated Fix Collection.
            - Added Project Thunder, Restored Pedestrians, Various Pedestrian Actions.
            - Minor .ini tweaks.
        - 24.07.2023:
            - Repackage mods to reduce folder bloat.
            - Added Road Texture Enhancement, Project Glass(+lighthing for bus stops), Dodgy Doc - Higher Quality, Rescaled Blista Compact, Player Outfit Texture Fixes, LCPD Buffalo Fix, Luis' Helmet Reflections Fix, Luis' Bag Texture Fix, Johnny's Shoe Texture Fix, Fixed Suit Display and borrowed a few fixes from Responsive Plus (dubbed Fix Collection later)
        - 20.07.2023:
            - Updated FusionFix.
            - Changed dxvk to dxvk-gplasync.
        - 19.07.2023:
            - Updated the Downgrader, ZolikaPatch, IV Tweaker, FusionFix, Shader Fixes.
            - Added Radio Downgrader, GTA Online QUB3D Background, Better Wardrobes, Traffic Cops in the Toolbooths, Xbox Rain Droplets, Fixed Pistol Sights.
            - Added Dualsense buttons to optionals.
            - Removed Pedestrians with Unused Clothing Restored and Varied Alderney State Trooper Ped due to potential incompatibilities.
        - 15.07.2023:
            - Added Liberty Tweaks.
        - 13.07.2023:
            - Fixed disappearing assets in Roman's taxi office.
            - Changed FPS limit in cutscenes to 32.
        - 12.07.2023:
            - Updated ZolikaPatch.
            - Added (newer) IV Fixes and Improvements, Liberty Ferry Terminal - Waiting Room Sign Fix, Sugar Chomps - Separate Signs, Pedestrians with Unused Clothes Restored, Varied Alderney State Trooper Ped, Higher Res Radio Logos, Improved Weapon Spec.
            - Moved Various Fixes to update folder due to compatibility issues.
            - Removed TBoGT Texture Quality Fix as Various Fixes already contains this fix fix.
            - Removed TBoGT Vehicle Fix from modloader as FusionFix already contains the fix.
            - Removed IVPresence.
        - 11.07.2023:
            - Fixed the main game crash problem.
        - 10.07.2023:
            - Updated the downgrader.
            - Added FusionFix 1.60 port by Zolika.
            - Fixed TLAD crash, changed Niko's hair file, now has no visual problems.
        - 09.07.2023:
            - Changed the downgrader - now bundled with the archive.
            - Removed IV Fixes and Improvements.
            - Added Various Fixes.
            - Added Dualshock buttons to optionals.
        - 08.07.2023:
            - Updated Shader Fixes.
            - Removed Simple Traffic Loader.
            - Mods completely repacked to use modloader instead.
        - 01.07.2023:
            - Updated Shader Fixes.
            - Repacked some mods.
        - 30.06.2023:
            - Updated Shader Fixes.
        - 26.06.2023:
            - Created the archive.
