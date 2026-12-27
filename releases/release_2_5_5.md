# V2.5.5

This is the OrcaSlicer V2.5.5 release, a maintenance update on top of 2.5.4. Thank you to everyone who reported problems with 2.5.4!

Your own presets are safer: a preset file that fails to load is kept instead of deleted, and a preset based on another of your presets loads. OrcaSlicer closes fully on Windows, and several crashes are gone, including one when slicing with a raft and **Infill combination**.

Solid infill stays off the walls on thin parts, bridges printed in another filament are anchored on their neighbors, and organic supports print their first layer under low overhangs. Namma printers and NOVTAU filaments have profiles.

**If you print Elegoo ASA-CF or PLA-CF**, their minimum nozzle temperatures went up, which can stop a project that mixes them with a cooler filament. See **Printer & Filament Profiles** below for how to slice it as before.

<!-- downloads:start -->

## Downloads

| Platform | File |
| --- | --- |
| Windows installer (x64) | [OrcaSlicer_Windows_Installer_V2.5.5_x64.exe](https://github.com/OrcaSlicer/OrcaSlicer/releases/download/v2.5.5/OrcaSlicer_Windows_Installer_V2.5.5_x64.exe) |
| Windows installer (ARM64) | [OrcaSlicer_Windows_Installer_V2.5.5_arm64.exe](https://github.com/OrcaSlicer/OrcaSlicer/releases/download/v2.5.5/OrcaSlicer_Windows_Installer_V2.5.5_arm64.exe) |
| Windows portable (x64) | [OrcaSlicer_Windows_V2.5.5_x64_portable.zip](https://github.com/OrcaSlicer/OrcaSlicer/releases/download/v2.5.5/OrcaSlicer_Windows_V2.5.5_x64_portable.zip) |
| Windows portable (ARM64) | [OrcaSlicer_Windows_V2.5.5_arm64_portable.zip](https://github.com/OrcaSlicer/OrcaSlicer/releases/download/v2.5.5/OrcaSlicer_Windows_V2.5.5_arm64_portable.zip) |
| macOS (Apple Silicon and Intel) | [OrcaSlicer_Mac_universal_V2.5.5.dmg](https://github.com/OrcaSlicer/OrcaSlicer/releases/download/v2.5.5/OrcaSlicer_Mac_universal_V2.5.5.dmg) |
| Linux AppImage (x86_64) | [OrcaSlicer_Linux_AppImage_Ubuntu2404_V2.5.5.AppImage](https://github.com/OrcaSlicer/OrcaSlicer/releases/download/v2.5.5/OrcaSlicer_Linux_AppImage_Ubuntu2404_V2.5.5.AppImage) |
| Linux AppImage (aarch64) | [OrcaSlicer_Linux_AppImage_Ubuntu2404_aarch64_V2.5.5.AppImage](https://github.com/OrcaSlicer/OrcaSlicer/releases/download/v2.5.5/OrcaSlicer_Linux_AppImage_Ubuntu2404_aarch64_V2.5.5.AppImage) |
| Linux Flatpak (x86_64) | [OrcaSlicer-Linux-flatpak_V2.5.5_x86_64.flatpak](https://github.com/OrcaSlicer/OrcaSlicer/releases/download/v2.5.5/OrcaSlicer-Linux-flatpak_V2.5.5_x86_64.flatpak) |
| Linux Flatpak (aarch64) | [OrcaSlicer-Linux-flatpak_V2.5.5_aarch64.flatpak](https://github.com/OrcaSlicer/OrcaSlicer/releases/download/v2.5.5/OrcaSlicer-Linux-flatpak_V2.5.5_aarch64.flatpak) |
| Windows debug symbols (for developers) | [Debug_PDB_V2.5.5_for_developers_only.7z](https://github.com/OrcaSlicer/OrcaSlicer/releases/download/v2.5.5/Debug_PDB_V2.5.5_for_developers_only.7z) |

<!-- downloads:end -->

# 🛠️ Bug Fixes

## Crashes & Hangs

* **OrcaSlicer closes fully on Windows** by @raistlin7447 in [18628](https://github.com/OrcaSlicer/OrcaSlicer/pull/18628)
    Closing the window ends OrcaSlicer on Windows, even while a plugin is stuck loading. Before, it could keep running in the background, and force-stopping it did not work.

* **No crash slicing with a raft and infill combination** by @thereprocase and @raistlin7447 in [18279](https://github.com/OrcaSlicer/OrcaSlicer/pull/18279)
    A raft and **Infill combination** can be used together. Slicing crashed when the first object layer was taller than **Infill combination - Max layer height**. Fixes #16474.

* **OrcaSlicer starts when it can't write its log file** by @theanswer156 and @raistlin7447 in [18367](https://github.com/OrcaSlicer/OrcaSlicer/pull/18367)
    OrcaSlicer opens without a log file if its log folder cannot be written to. It used to quit at startup without a message.

* **The object list no longer freezes an import** by @HanifKoh in [18201](https://github.com/OrcaSlicer/OrcaSlicer/pull/18201)
    Importing a second object finishes on Windows. At some window heights the **Loading** dialog could hang, because the object list kept scrolling itself as its scrollbar came and went. Fixes #17982.

* **No crash closing OrcaSlicer on Linux** by @JnRDesign in [18370](https://github.com/OrcaSlicer/OrcaSlicer/pull/18370)
    OrcaSlicer closes cleanly on Linux. It could crash as the object list was being closed. Fixes #15925.

* **No crash connecting a Bambu Lab H3C in the Flatpak** by @JnRDesign in [18369](https://github.com/OrcaSlicer/OrcaSlicer/pull/18369) — the first status message from an H3C could crash OrcaSlicer.

* **No crash comparing two printer presets** by @deltafactory in [18392](https://github.com/OrcaSlicer/OrcaSlicer/pull/18392) — a printer with no extruder offset could crash the comparison, and shows **Undefined** instead.

* **No crash selecting an object with several instances while a tool is open** by @yw4z in [18545](https://github.com/OrcaSlicer/OrcaSlicer/pull/18545) — clicking one in the object list with a painting tool, Cut, Brim ears or Mesh Boolean open could crash.

* **No crash returning from the assembly view** by @yw4z in [18562](https://github.com/OrcaSlicer/OrcaSlicer/pull/18562) — going back to the 3D view with a paint tool still open could crash.

## Slicing & Print Quality

* **Solid infill stays off the walls** by @ZimengXiong in [18675](https://github.com/OrcaSlicer/OrcaSlicer/pull/18675)
    Thin sections, such as the material between two holes, print their walls cleanly on every layer. With the Arachne wall generator, some layers got solid infill on top of the walls while the layers above and below were fine. Fixes #10167.

* **Bridges in another filament are anchored on their neighbors** by @RF47 and @ianalexis in [17382](https://github.com/OrcaSlicer/OrcaSlicer/pull/17382)
    In a multi-material print, a bridge in a different filament rests on the supported area around it, as a single-material bridge does. It used to get walls of its own, printed in mid air, and often ran the long way across. Fixes #2845, #4234, #6328 and #7352.

* **Organic supports print their first layer under low overhangs** by @gaoxiao67 and @ianalexis in [18270](https://github.com/OrcaSlicer/OrcaSlicer/pull/18270)
    Without a raft, organic supports under a low overhang get a footprint on the build plate. The first layer was left empty there, so the support started in mid air.

* **Supports are updated after a wall setting changes** by @valerii-bokhan in [18618](https://github.com/OrcaSlicer/OrcaSlicer/pull/18618)
    Supports that skip bridges are generated again when the walls they depend on change. The old supports used to be kept, so a bridge that needed support could print without it.

* **Solid infill as narrow as the layer height slices** by @kisslorand in [18543](https://github.com/OrcaSlicer/OrcaSlicer/pull/18543)
    A solid infill line width equal to the layer height works. It could stop slicing with an error. Fixes #18540.

* **Painted fuzzy skin with a point distance of 0 slices** by @ianalexis in [43c3b24](https://github.com/OrcaSlicer/OrcaSlicer/commit/43c3b24731564a835cf2429a20c3954177ca0eb8)
    Fuzzy skin is left off when its values are out of range. On an object painted with fuzzy skin, a point distance of 0 used up all memory while slicing.

* **Extra length on restart needs a retraction** by @HanifKoh in [18062](https://github.com/OrcaSlicer/OrcaSlicer/pull/18062)
    **Extra length on restart** is only added after a retraction that has a length. With the retraction length at 0 it was still pushed out after every travel, which put far too much filament into the print. Fixes #18044.

* **An object's own small support perimeter settings are used** by @valerii-bokhan in [18451](https://github.com/OrcaSlicer/OrcaSlicer/pull/18451)
    **Small support perimeters** and its threshold, set on an object, apply to that object's supports instead of being ignored. Parts, modifiers and layer ranges no longer offer them, because supports never used them there.

* **No M73 lines before pauses when they are turned off** by @raistlin7447 in [18658](https://github.com/OrcaSlicer/OrcaSlicer/pull/18658)
    **Disable set remaining print time** removes every `M73` line. A print with several pauses still got one before each pause but the last. Fixes #18634.

* **Pressure advance works on Anycubic's Klipper** by @MineTech13 in [18413](https://github.com/OrcaSlicer/OrcaSlicer/pull/18413)
    Printers running Anycubic's own version of Klipper use the pressure advance you set. They read the command as 0, with no error message.

## Prime Tower & Multi-Material

* **No blob on the Type 2 prime tower** by @igiannakas in [18433](https://github.com/OrcaSlicer/OrcaSlicer/pull/18433)
    The nozzle no longer primes on reaching the tower when the outgoing filament is not rammed, which left a small blob. This affected toolchangers without multitool ramming and setups where the firmware unloads the filament, such as Happy Hare and AFC. Fixes #10536.

* **No string from the part to the Type 1 prime tower** by @DIEHARDave in [18538](https://github.com/OrcaSlicer/OrcaSlicer/pull/18538)
    The nozzle travels to the tower before it starts to extrude. On printers with an empty **Change filament G-code**, some filament changes dragged a string across the bed instead.

* **16 filaments and a mixed color can be sent** by @nuclearmistake in [18633](https://github.com/OrcaSlicer/OrcaSlicer/pull/18633)
    Only physical filaments count toward a printer's color limit. On a printer with a 16-color limit, a mixed color counted as a 17th and blocked sending.

* **Sliced files record each rack hotend's size** by @JnRDesign in [18414](https://github.com/OrcaSlicer/OrcaSlicer/pull/18414)
    On printers with a hotend rack, such as the Bambu Lab H2C and H3C, a sliced 3MF lists each hotend with its own diameter. A 0.6 mm hotend was listed as 0.4 mm, although the G-code was right.

## Presets & Projects

* **A user preset that fails to load is kept** by @colintrachte and @raistlin7447 in [17936](https://github.com/OrcaSlicer/OrcaSlicer/pull/17936)
    A preset file that cannot be read stays on disk and is skipped. OrcaSlicer used to delete it, even when the cause was temporary, such as another program locking the file. Reported in #13075.

* **A preset based on another of your presets loads** by @packerlschupfer and @HanifKoh in [17782](https://github.com/OrcaSlicer/OrcaSlicer/pull/17782)
    User presets can inherit from each other, in the app and on the command line. The one built on the other was dropped when presets were loaded. Fixes #15604.

* **The preset backup works with linked folders on Windows** by @raistlin7447 in [18509](https://github.com/OrcaSlicer/OrcaSlicer/pull/18509)
    The backup made at each new version copies what a linked preset folder holds. It failed if you had moved a preset folder to another drive or a synced folder and linked to it. Fixes #18436.

* **Picking a nozzle variant works on your own printer profile** by @yw4z in [17659](https://github.com/OrcaSlicer/OrcaSlicer/pull/17659)
    Choosing another nozzle size switches the printer when one of your own printer profiles is selected. It did nothing before. Fixes #17875 and #17998.

* **A sliced 3MF keeps its printer** by @raistlin7447 in [17923](https://github.com/OrcaSlicer/OrcaSlicer/pull/17923)
    Opening a sliced 3MF keeps the printer it was sliced for, even with a different one connected. Switching to the connected printer hid the mismatch. Fixes #17737.

## Calibration

* **The pressure advance pattern uses your printer's own commands** by @raistlin7447 in [18459](https://github.com/OrcaSlicer/OrcaSlicer/pull/18459)
    Marlin and RepRapFirmware printers get commands they can read. The pattern always wrote a Klipper command, which Prusa printers reported as "GCODE CROPPED". Fixes #18440.

* **The pressure advance pattern can be canceled on Klipper** by @raistlin7447 in [18469](https://github.com/OrcaSlicer/OrcaSlicer/pull/18469) — canceling the pattern's object from the printer did nothing.

* **Flow rate calibration prints single infill lines** by @jssrom in [18611](https://github.com/OrcaSlicer/OrcaSlicer/pull/18611)
    The calibration objects ignore **Fill Multiline** in your process profile, which changed how their infill printed. Fixes #18580.

## Belt Printers

* **Parts longer than the bed are accepted** by @HanifKoh in [17435](https://github.com/OrcaSlicer/OrcaSlicer/pull/17435)
    With **Infinite Y axis** on, a part can run past the end of the bed. It was reported as outside the plate and could not be sliced. Fixes #17396.

* **G-code is right on second-row plates** by @raistlin7447 in [18602](https://github.com/OrcaSlicer/OrcaSlicer/pull/18602) — a part on a plate in the second row exported G-code shifted by the distance between plates.

## Command Line

* **The command line uses the printer's own bed type** by @packerlschupfer in [15598](https://github.com/OrcaSlicer/OrcaSlicer/pull/15598)
    Slicing without a project picks the bed type the app would, so the bed temperature matches. It always used **Cool Plate**, whichever printer was chosen.

* **Fifteen stock printers slice from the command line** by @raistlin7447 in [18020](https://github.com/OrcaSlicer/OrcaSlicer/pull/18020)
    The Creality K2 and fourteen other stock printers no longer stop with a value out of range error. A few filament values were corrected as well: exhaust fan speeds on four Cubicon filaments, the RH3D TPU fan speed, and the Z shrinkage of **Generic ABS** on the Prusa CORE One INDX. Fixes #17996.

* **No crash with a self-contained multi-nozzle preset** by @raistlin7447 in [18511](https://github.com/OrcaSlicer/OrcaSlicer/pull/18511)
    A complete, flattened printer preset for a multi-nozzle printer, such as the Snapmaker U1, slices instead of crashing. Fixes #18439.

## Interface Fixes

* **Mesh Boolean leaves the result in place** by @yw4z and @HanifKoh in [18014](https://github.com/OrcaSlicer/OrcaSlicer/pull/18014)
    The result of a union, difference or intersection stays where the original parts were. It could move away from them.

* **The preview shows the right nozzle temperature** by @ianalexis in [18391](https://github.com/OrcaSlicer/OrcaSlicer/pull/18391)
    Start G-code that turns off another tool's heater, as on the Flashforge Adventurer 3, no longer makes the temperature view show 0 °C for the whole print.

* **Preferences fits on small screens** by @MisterAnderson91 and @yw4z in [18481](https://github.com/OrcaSlicer/OrcaSlicer/pull/18481)
    The dialog shrinks to fit when display scaling is high. On Windows it could open taller than the screen, with its title bar out of reach.

* **Title bar menus close when clicked again on Windows** by @yw4z in [18585](https://github.com/OrcaSlicer/OrcaSlicer/pull/18585)
    Clicking **File** or **Calibration** with its menu open closes the menu. It used to open again at once, and title bar buttons could stay highlighted after a double click.

* **Focus mode shows every plate** by @Calcousin55 and @yw4z in [18505](https://github.com/OrcaSlicer/OrcaSlicer/pull/18505) — after opening a project with several plates, the plate switcher in Focus mode showed only the first thumbnail.

* **The origin axes stay a sensible size** by @yw4z in [18546](https://github.com/OrcaSlicer/OrcaSlicer/pull/18546) — on tall printers and belt printers, the axes drawn at the origin covered much of the plate.

* **Speed Dial finds names with a dash** by @valerii-bokhan in [18620](https://github.com/OrcaSlicer/OrcaSlicer/pull/18620) — typing a hyphen finds names written with a dash, such as "10–25%".

## Linux & macOS

* **Clone makes as many copies as you type on macOS** by @Kvintus and @raistlin7447 in [18142](https://github.com/OrcaSlicer/OrcaSlicer/pull/18142)
    Typing a number in the **Clone** dialog and confirming makes that many copies. It made only one. Fixes #18141.

* **The 3D mouse dead zone works with spacenavd** by @tommasobbianchi in [18480](https://github.com/OrcaSlicer/OrcaSlicer/pull/18480)
    The dead zone sliders in the 3Dconnexion settings take effect on Linux when the mouse is read through spacenavd. If you had set a dead zone there, you will notice it from this version on.

## Printer Connectivity & Cloud

* **The Bambu liveview keeps up** by @HanifKoh in [17477](https://github.com/OrcaSlicer/OrcaSlicer/pull/17477)
    The camera view skips ahead when it falls behind. It used to lag further the longer it ran, most of all with OrcaSlicer in the background, and never caught up. Fixes #15838.

* **Creality uploads go to the right port** by @tofuliang in [18529](https://github.com/OrcaSlicer/OrcaSlicer/pull/18529)
    Uploads and requests to Creality printers such as the K2 use the right port over LAN. This follows up on the Creality fix in 2.5.4.

* **Device (Web) opens the printer's web interface** by @edusperoni in [17893](https://github.com/OrcaSlicer/OrcaSlicer/pull/17893)
    For printers connected through a Moonraker printer agent, **Device (Web)** opens the printer's own web interface, such as Fluidd or Mainsail. It opened Moonraker's welcome page. Fixes #17634.

* **Bambu login says when the plug-in is missing** by @SimonTil in [18563](https://github.com/OrcaSlicer/OrcaSlicer/pull/18563)
    With **Enable Bambu network plug-in** off, logging in says that the plug-in is missing and links to the download. It asked for a restart, which did not help.

# 🖨️ Printer & Filament Profiles

## New Printer Profiles

* **Namma printers** by @Jonathan-Namma and @ianalexis in [18144](https://github.com/OrcaSlicer/OrcaSlicer/pull/18144)
    Profiles for the ANA 300 HT, 300G, 300X, 300X V2 and 600X, the EVA 500 and EVA 1000, and the Lucy 300Y. The 300X, 300X V2 and 600X also have copy and mirror modes.

## New Filament Profiles

* **NOVTAU filaments** by @JongLeeP and @ianalexis in [17509](https://github.com/OrcaSlicer/OrcaSlicer/pull/17509)
    Profiles for 22 NOVTAU filaments in its PLA, PETG, PET, ABS and ASA lines, including carbon and glass fiber versions.

## Profile Updates & Fixes

* **Elegoo reinforced filaments match ELEGOO's values** by @thelegendtubaguy in [17822](https://github.com/OrcaSlicer/OrcaSlicer/pull/17822)
    The densities of ASA-CF, PAHT-CF, PETG-CF, PETG-GF and PLA-CF were corrected, and PAHT-CF uses a 100 °C hot plate. The minimum nozzle temperature is 250 °C for ASA-CF, up from 240, and 210 °C for PLA-CF, up from 190.

    On a single-nozzle printer, a project that pairs PLA-CF with a filament printed below 210 °C stops with a mixed temperature message, where it sliced before. To slice it as before, turn on **Remove mixed temperature restriction** in **Preferences > Control > Slicing**. Fixes #17689, #17690 and #17692.

* **Reinforced filaments have the right type and nozzle hardness** by @thelegendtubaguy in [17821](https://github.com/OrcaSlicer/OrcaSlicer/pull/17821)
    Many carbon and glass fiber filaments are listed as reinforced, and OrcaSlicer checks that the nozzle is hard enough for them. They were listed as the plain material or accepted a soft nozzle. If a filament slot no longer matches one of them exactly, select the filament again. Fixes #17685 and #17686.

* **Fiberon PA612-CF and Polymaker HT-PLA-GF bed and cooling settings** by @thelegendtubaguy in [17823](https://github.com/OrcaSlicer/OrcaSlicer/pull/17823)
    PA612-CF prints on a 50 °C bed with the part cooling fan off, and HT-PLA-GF on a 55 °C bed, in line with Polymaker's published settings. Fixes #17687 and #17688.

* **69 printers start on the right process** by @raistlin7447 in [18519](https://github.com/OrcaSlicer/OrcaSlicer/pull/18519)
    Selecting one of these printers picks the process its maker meant. Their profiles named one that does not exist, so OrcaSlicer took the first in the list: the Creality K1C, for example, started on 0.08 mm layers instead of 0.20 mm.

* **The Lulzbot Mini 1 no longer extrudes after a print** by @j2043 in [18555](https://github.com/OrcaSlicer/OrcaSlicer/pull/18555) — its end G-code pushed out about 5 mm of filament at the end of every print.

# 🗪 Localization

* Translation catalogs refreshed for 2.5.5, by @HanifKoh in [0797cd9](https://github.com/OrcaSlicer/OrcaSlicer/commit/0797cd9e9add37a4c3f60c69476ba95928cffe34)

---

# ❤️ Support OrcaSlicer

> **OrcaSlicer is — and will remain — free and open source.**
>
> Every release represents countless hours of behind-the-scenes work: building features, fixing bugs, validating profiles, and testing across real machines.
>
> If OrcaSlicer helps you bring ideas to life, please consider supporting the project. Donations are used to support the open-source contributors who help build and maintain OrcaSlicer, and to cover project costs such as servers, development tools, test machines, filament, printer parts, and other infrastructure.
>
> Your support helps us keep improving OrcaSlicer for everyone — while keeping the project free, open, and community-driven.
>
> **Thank you for being part of the OrcaSlicer journey.** 🙏

<p align="center">
  <a href="https://ko-fi.com/G2G5IP3CP"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Support on Ko-fi"></a>
</p>
<p align="center">
  <a href="https://paypal.me/softfever3d"><img src="https://img.shields.io/badge/PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="Donate via PayPal"></a>
</p>
