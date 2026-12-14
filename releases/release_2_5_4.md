# V2.5.4

This is the OrcaSlicer V2.5.4 release, a maintenance update on top of 2.5.3. Thank you to everyone who reported problems with 2.5.3!

It clears a long list of crashes and hangs: on closing, after arranging, while dragging a part across a surface, and when deleting a plate with objects on it. Sending a print through a printer agent no longer hangs on Windows, and on macOS system text replacement no longer rewrites what you type into G-code fields.

**Extra bridge layers (beta)** no longer leaves gaps above an internal bridge, support enforcers honor **On build plate only**, and the prime tower stays where you put it on a bed whose origin is its center. **PrintaLot** filaments have profiles, and Creality K-series printers can be sent to over LAN again.

**If you print on a Prusa**, see **Printer & Filament Profiles** below: bed temperatures, the MK4S filaments and the MK4 MMU3 presets now match PrusaSlicer, and the MINI has its own Generic ABS and PETG.

<!-- downloads:start -->

## Downloads

| Platform | File |
| --- | --- |
| Windows installer (x64) | [OrcaSlicer_Windows_Installer_V2.5.4_x64.exe](https://github.com/OrcaSlicer/OrcaSlicer/releases/download/v2.5.4/OrcaSlicer_Windows_Installer_V2.5.4_x64.exe) |
| Windows installer (ARM64) | [OrcaSlicer_Windows_Installer_V2.5.4_arm64.exe](https://github.com/OrcaSlicer/OrcaSlicer/releases/download/v2.5.4/OrcaSlicer_Windows_Installer_V2.5.4_arm64.exe) |
| Windows portable (x64) | [OrcaSlicer_Windows_V2.5.4_x64_portable.zip](https://github.com/OrcaSlicer/OrcaSlicer/releases/download/v2.5.4/OrcaSlicer_Windows_V2.5.4_x64_portable.zip) |
| Windows portable (ARM64) | [OrcaSlicer_Windows_V2.5.4_arm64_portable.zip](https://github.com/OrcaSlicer/OrcaSlicer/releases/download/v2.5.4/OrcaSlicer_Windows_V2.5.4_arm64_portable.zip) |
| macOS (Apple Silicon and Intel) | [OrcaSlicer_Mac_universal_V2.5.4.dmg](https://github.com/OrcaSlicer/OrcaSlicer/releases/download/v2.5.4/OrcaSlicer_Mac_universal_V2.5.4.dmg) |
| Linux AppImage (x86_64) | [OrcaSlicer_Linux_AppImage_Ubuntu2404_V2.5.4.AppImage](https://github.com/OrcaSlicer/OrcaSlicer/releases/download/v2.5.4/OrcaSlicer_Linux_AppImage_Ubuntu2404_V2.5.4.AppImage) |
| Linux AppImage (aarch64) | [OrcaSlicer_Linux_AppImage_Ubuntu2404_aarch64_V2.5.4.AppImage](https://github.com/OrcaSlicer/OrcaSlicer/releases/download/v2.5.4/OrcaSlicer_Linux_AppImage_Ubuntu2404_aarch64_V2.5.4.AppImage) |
| Linux Flatpak (x86_64) | [OrcaSlicer-Linux-flatpak_V2.5.4_x86_64.flatpak](https://github.com/OrcaSlicer/OrcaSlicer/releases/download/v2.5.4/OrcaSlicer-Linux-flatpak_V2.5.4_x86_64.flatpak) |
| Linux Flatpak (aarch64) | [OrcaSlicer-Linux-flatpak_V2.5.4_aarch64.flatpak](https://github.com/OrcaSlicer/OrcaSlicer/releases/download/v2.5.4/OrcaSlicer-Linux-flatpak_V2.5.4_aarch64.flatpak) |
| Windows debug symbols (for developers) | [Debug_PDB_V2.5.4_for_developers_only.7z](https://github.com/OrcaSlicer/OrcaSlicer/releases/download/v2.5.4/Debug_PDB_V2.5.4_for_developers_only.7z) |

<!-- downloads:end -->

# 🌊 New Features & Improvements

* **Mapping a filament to the external spool turns the QIDI Box off** by @thelegendtubaguy in [18258](https://github.com/OrcaSlicer/OrcaSlicer/pull/18258)
    On a QIDI printer with a Box attached, picking the external spool for a filament had no effect, because the print still started with the Box enabled. Choosing the external spool now switches the Box off for that print.

* **A plugin that fails to load says why** by @bboe in [18091](https://github.com/OrcaSlicer/OrcaSlicer/pull/18091)
    A plugin whose import failed was reported as failed with nothing to go on. The error from the import is shown, so a missing dependency or a syntax error in the plugin is visible without digging through the log.

# 🛠️ Bug Fixes

## Crashes & Hangs

* **No crashes closing, arranging, or dragging a part across a surface** by @ianalexis in [17682](https://github.com/OrcaSlicer/OrcaSlicer/pull/17682)
    Fourteen crash fixes ported from Bambu Studio and Snapmaker Orca. They cover quitting while a preset sync or a macOS drive scan is still running, the object list after an arrange, dragging a part across a surface, Shift-clicking empty space, the Move, Rotate and Scale tools with nothing selected, an empty daily tips file, an open dialog remembering a folder with non-Latin characters, and tracing color boundaries on a large texture.

* **No hang on exit, and no crash renaming in the object list** by @ianalexis in [18227](https://github.com/OrcaSlicer/OrcaSlicer/pull/18227)
    OrcaSlicer and the command line could hang on exit when the backup thread stopped while holding its lock. Renaming an object and then deleting its row, or cancelling a plate's name edit after deleting the plate, could crash. Ported from Bambu Studio 2.9.2.

* **No crash deleting a plate with objects on it** by @elegoo-songchuan in [18057](https://github.com/OrcaSlicer/OrcaSlicer/pull/18057)
    Deleting a plate that still held objects, or closing OrcaSlicer with a model loaded, could crash.

* **No crash when a Bambu Lab H3C connects** by @averydev in [17974](https://github.com/OrcaSlicer/OrcaSlicer/pull/17974)
    Selecting a Bambu Lab H3C crashed OrcaSlicer, or left the Device tab showing no readings at all.

* **No crash closing the bed shape dialog on an invalid value** by @MhzDev in [18356](https://github.com/OrcaSlicer/OrcaSlicer/pull/18356)
    Closing **Printer settings > Basic information > Printable space** with a value the dialog could not read crashed OrcaSlicer.

* **No hang sending a print through a printer agent on Windows** by @raistlin7447 in [18189](https://github.com/OrcaSlicer/OrcaSlicer/pull/18189)
    Sending a print to a printer agent could leave the interface frozen on Windows until the send finished or the app was killed.

* **No crash quitting or switching language during a calibration send** by @raistlin7447 in [18206](https://github.com/OrcaSlicer/OrcaSlicer/pull/18206)
    Quitting OrcaSlicer or changing the interface language while a calibration print was being sent could crash it.

* **Settings pages stop leaving controls behind** by @deltafactory in [18208](https://github.com/OrcaSlicer/OrcaSlicer/pull/18208)
    On Windows and macOS, a few kinds of settings field were left behind as hidden windows on every visit to a settings page, so the app's window and drawing handle counts climbed for as long as it ran. They are destroyed now and the counts stay flat. This does not change the slow tab switching reported in #997.

## Slicing & Print Quality

* **No gaps above an internal bridge with extra bridge layers** by @rblumen in [18011](https://github.com/OrcaSlicer/OrcaSlicer/pull/18011)
    With **Extra bridge layers (beta)** on, the layer above an internal bridge was left with holes beside it where the bridge met the surrounding solid infill. Models sliced without the option are unchanged.

* **Support enforcers honor On build plate only** by @kisslorand in [18113](https://github.com/OrcaSlicer/OrcaSlicer/pull/18113)
    With **On build plate only** on, a normal support enforcer still grew support from the top of the model instead of only from the plate. Fixes #17989.

* **Ironing the support interface works on tree supports** by @karailker in [15159](https://github.com/OrcaSlicer/OrcaSlicer/pull/15159)
    Ironing the support interface did nothing on the **Tree Slim**, **Tree Strong** and **Tree Hybrid** support styles. Fixes #10840.

* **Grid support keeps its fill lines under a distant support** by @igiannakas in [18352](https://github.com/OrcaSlicer/OrcaSlicer/pull/18352)
    A column of grid support lost one of its fill lines where another support sat above it further up the model, leaving that column weaker than the rest.

* **Bottom shell thickness can be edited in spiral vase mode** by @mark-z-r in [11496](https://github.com/OrcaSlicer/OrcaSlicer/pull/11496)
    **Bottom shell thickness** was locked while **Spiral vase** was on, so a vase could not be given a thicker base. Fixes #11490.

* **Size compensation is dropped where fuzzy skin is painted** by @raistlin7447 in [18136](https://github.com/OrcaSlicer/OrcaSlicer/pull/18136)
    An object painted with fuzzy skin was also sliced with **X-Y contour compensation** and **X-Y hole compensation** applied, which the unpainted object is not. Objects with no fuzzy skin painting slice exactly as before.

* **A modifier that only changes the sparse infill flow ratio is applied** by @JnRDesign in [17994](https://github.com/OrcaSlicer/OrcaSlicer/pull/17994)
    A modifier mesh that changed nothing but **Sparse infill flow ratio** was ignored, so the infill inside it printed at the object's ratio. Fixes #17879.

* **Shrinkage is applied to a model painted all over with one filament** by @FawwazLawal in [18065](https://github.com/OrcaSlicer/OrcaSlicer/pull/18065)
    A model painted entirely in one filament warned that **Shrinkage (XY)** could not be applied, and then did not apply it. Fixes #17906.

* **Printing By object, the nozzle clears finished objects** by @raistlin7447 in [18153](https://github.com/OrcaSlicer/OrcaSlicer/pull/18153)
    With **Print sequence** set to **By object**, a filament change lifted the nozzle, and the travel to the next object then dropped back to the old height, so the nozzle could drag purge across an object that was already finished. It now travels at the height the filament change lifted to. Fixes #17990.

* **The first layer area covers every copy of a model** by @ghzserg in [17885](https://github.com/OrcaSlicer/OrcaSlicer/pull/17885)
    The first-layer print area written into the G-code covered only one copy when instances were grouped, so a printer using it to check or level the first layer saw the wrong region.

* **Chamber commands are only written for printers that can heat a chamber** by @dewi-ny-je in [17353](https://github.com/OrcaSlicer/OrcaSlicer/pull/17353)
    Chamber temperature commands were written for printers with no heated chamber, which some firmware answers with an error. They are written only when the printer declares chamber temperature control. Fixes #17352.

* **A filament with a bed temperature of 0 slices** by @ianalexis in [18109](https://github.com/OrcaSlicer/OrcaSlicer/pull/18109) — a filament whose bed temperature is 0, which is how an unheated bed is set up, stopped the plate from slicing on printers other than Bambu Lab.

* **The printer screen shows the bed temperature, not a formula name** by @dexxiez in [15067](https://github.com/OrcaSlicer/OrcaSlicer/pull/15067) — non-Bambu printers were sent the name of the bed temperature formula where the temperature belonged, so the printer's own screen showed text instead of a number.

* **Indented custom G-code counts toward the estimates** by @JnRDesign in [17993](https://github.com/OrcaSlicer/OrcaSlicer/pull/17993)
    Custom G-code written with leading spaces or tabs was skipped by the time and flush estimates, so a print with indented start or layer change G-code was estimated short. Fixes #17980.

## Prime Tower & Multi-Material

* **The prime tower stays where you put it on a center-origin bed** by @ianalexis in [18219](https://github.com/OrcaSlicer/OrcaSlicer/pull/18219)
    On a printer whose bed origin is its center, dragging the prime tower snapped it back to where it started. Fixes #18176.

* **The prime tower filament estimate is right on MMU3 printers** by @MhzDev in [18260](https://github.com/OrcaSlicer/OrcaSlicer/pull/18260)
    On the MK4 MMU3 and printers set up the same way, the prime tower was estimated to use far more filament than it does, which also inflated the total for the print. Fixes #8894.

* **Prime tower volume is counted against the right filament on a toolchanger** by @anselor in [18097](https://github.com/OrcaSlicer/OrcaSlicer/pull/18097)
    On a toolchanger, the filament a prime tower section used was added to another filament's total, so the per-filament figures in the preview did not match what the print consumes.

* **Support-only filaments go on the X2D's Bowden nozzle** by @raistlin7447 in [18154](https://github.com/OrcaSlicer/OrcaSlicer/pull/18154)
    On the Bambu Lab X2D, a filament marked for support only was grouped onto the Direct Drive nozzle, leaving support material on the nozzle meant for the model. Fixes #17965.

* **The filament mapping popup takes a slot for a nozzle 1 filament** by @ghzserg in [18224](https://github.com/OrcaSlicer/OrcaSlicer/pull/18224) — on a printer agent with one extruder, the mapping popup offered no slot for the first filament, so the mapping could not be completed.

* **Every filament on the command line uses its own settings** by @raistlin7447 in [17779](https://github.com/OrcaSlicer/OrcaSlicer/pull/17779)
    Slicing from the command line, every filament after the first was given filament 1's settings, so a multicolor project printed at the wrong temperatures and flow. Fixes #17772.

## Presets & Projects

* **Your filament presets stay yours when a project reopens** by @FartmanAndBurps in [18277](https://github.com/OrcaSlicer/OrcaSlicer/pull/18277)
    Reopening a multi-filament 3MF turned your own filament presets into project presets, every time, so the list filled up with copies and edits went to the copy instead of your preset. Fixes #18265.

* **A bundled printer can be saved in the Connection dialog** by @Noisyfox in [18257](https://github.com/OrcaSlicer/OrcaSlicer/pull/18257)
    The Connection dialog would not accept a name for a printer that came from a bundle, so its connection could not be saved. Exporting presets also listed system presets, which cannot be exported, alongside your own.

* **The delete button appears for your presets, not the system ones** by @raistlin7447 in [18357](https://github.com/OrcaSlicer/OrcaSlicer/pull/18357)
    The delete preset button was hidden on user presets, which can be deleted, and shown on system presets, which cannot.

* **A saved printer keeps its own model** by @mmalpartida in [17969](https://github.com/OrcaSlicer/OrcaSlicer/pull/17969) and [18132](https://github.com/OrcaSlicer/OrcaSlicer/pull/18132)
    A printer you had saved took its model from whichever preset happened to be selected, so filament sync warned that the printer and the preset did not match, and since 2.5.3 selecting another preset and restarting replaced the saved model for good.

* **Closing the setup wizard no longer locks OrcaSlicer in Stealth mode** by @tommasobbianchi in [15265](https://github.com/OrcaSlicer/OrcaSlicer/pull/15265)
    Closing the setup wizard instead of finishing it left **Stealth mode** on for good, so logging in afterwards did not switch the cloud features back on. Fixes #15239.

## Interface Fixes

* **A height range deletes, and a grouped dropdown opens on your selection** by @ianalexis in [18226](https://github.com/OrcaSlicer/OrcaSlicer/pull/18226)
    Four interface fixes ported from Bambu Studio 2.9.2. Clicking a layer or height range name in the object list turned the list's keyboard shortcuts off, so Delete did nothing until you clicked elsewhere. A dropdown with grouped entries, such as the filament list, scrolled to the wrong row and could open blank. Adding a filament now copies the last physical filament rather than the first.

* **Canvas number fields take a comma or a point** by @raistlin7447 in [18188](https://github.com/OrcaSlicer/OrcaSlicer/pull/18188)
    The number fields on the 3D canvas accepted only one of the two decimal separators, so typing a decimal the way your language writes it was rejected. Both are accepted now, whatever the language. Fixes #8381.

* **Sketch dimensions take decimals in comma languages** by @jmichelsen in [18163](https://github.com/OrcaSlicer/OrcaSlicer/pull/18163)
    In a language that writes decimals with a comma, the sketch tool refused decimal dimensions. Fixes #18047.

* **Color Painting shows filaments added in the sidebar** by @yw4z in [17903](https://github.com/OrcaSlicer/OrcaSlicer/pull/17903)
    Filaments added or edited in the sidebar did not appear in the Color Painting gizmo until the project was reopened.

* **The texture displacement preview lets you see your strokes** by @yw4z in [17928](https://github.com/OrcaSlicer/OrcaSlicer/pull/17928)
    The displacement preview covered the paint while you were painting, so you could not see where the stroke was landing. It is see-through during a stroke.

* **Thumbnails of a painted object keep their colors** by @yw4z in [18037](https://github.com/OrcaSlicer/OrcaSlicer/pull/18037)
    An object sliced while it was selected got a brightened thumbnail, because the selection highlight was captured with it, and remapping colors on the AMS reused that thumbnail instead of a fresh one.

* **The floating sidebar's close button works** by @yw4z in [18050](https://github.com/OrcaSlicer/OrcaSlicer/pull/18050) — clicking the close button on the undocked sidebar did nothing; it docks the sidebar again.

* **Objects list tooltips show on Linux** by @JnRDesign in [18205](https://github.com/OrcaSlicer/OrcaSlicer/pull/18205) — the icons in the Objects list had no tooltips on Linux.

* **Cutting one copy leaves the others as they were** by @Noisyfox in [17995](https://github.com/OrcaSlicer/OrcaSlicer/pull/17995)
    Cutting a copy that had been rotated turned every other copy of the object by that same angle.

* **Layers keep their filament colors when a change pauses** by @JnRDesign in [18185](https://github.com/OrcaSlicer/OrcaSlicer/pull/18185)
    In the preview, layers containing a filament change were drawn gray when the change G-code included a pause, instead of in the filament colors. Fixes #18035.

* **Klipper start G-code that restores its state previews at the right height** by @JnRDesign in [18006](https://github.com/OrcaSlicer/OrcaSlicer/pull/18006)
    Start G-code using Klipper's `SAVE_GCODE_STATE` and `RESTORE_GCODE_STATE` left the preview showing every layer too high. Fixes #17428.

* **Non-Latin filament names read correctly on Windows** by @Noisyfox in [18033](https://github.com/OrcaSlicer/OrcaSlicer/pull/18033)
    Filament names in non-Latin alphabets were garbled in the AMS display and in flow dynamics calibration on Windows.

* **Windows tooltips follow a theme switch** by @kisslorand in [18160](https://github.com/OrcaSlicer/OrcaSlicer/pull/18160) — a tooltip already on screen kept the old theme's colors after switching between light and dark on Windows.

* **The calibration group box stops painting over its controls** by @gaishnik94-ship-it in [18008](https://github.com/OrcaSlicer/OrcaSlicer/pull/18008) — on Windows, the group box on the Calibration tab painted over the controls inside it.

* **The settings dialog stays above the main window on Windows** by @anselor in [18003](https://github.com/OrcaSlicer/OrcaSlicer/pull/18003) — the main window could come forward over the open settings dialog, which then could not be reached without moving it.

## Linux & macOS

* **macOS stops rewriting what you type into G-code fields** by @raistlin7447 and @FawwazLawal in [18094](https://github.com/OrcaSlicer/OrcaSlicer/pull/18094) and [17976](https://github.com/OrcaSlicer/OrcaSlicer/pull/17976)
    macOS text replacement turned straight quotes into curly ones and hyphens into dashes in custom G-code fields, both single-line and multiline, which left start G-code the slicer could not read. Substitution is off in those fields now. Fixes #17914.

* **macOS dialogs stay above the main window after Cmd+Tab** by @pytrck in [18231](https://github.com/OrcaSlicer/OrcaSlicer/pull/18231)
    Switching away from OrcaSlicer and back with Cmd+Tab put the main window in front of an open dialog, which then could not be reached.

* **Save As opens in the project folder on Linux** by @juusma-a11y in [15447](https://github.com/OrcaSlicer/OrcaSlicer/pull/15447) — Save As opened in the log folder on Linux instead of the folder the project came from.

## Printer Connectivity & Cloud

* **Creality K-series printers accept LAN sends and prints again** by @tofuliang in [18138](https://github.com/OrcaSlicer/OrcaSlicer/pull/18138)
    Sending a job to a Creality K-series printer over the local network was blocked before the upload started: the dialog timed out, or refused the printer for having no storage, and an upload that did start was rejected. Sending and printing work again, and the send no longer leaves a stray file on the printer. QIDI, Snapmaker and Bambu Lab printers are unaffected.

* **The Moonraker agent starts prints on more Klipper printers** by @ghzserg in [18247](https://github.com/OrcaSlicer/OrcaSlicer/pull/18247)
    The printer agent could not start a print on some Klipper setups. It now uses Moonraker's print start API, which those printers accept.

* **A Moonraker fallback start prints the plate you chose** by @FartmanAndBurps in [18276](https://github.com/OrcaSlicer/OrcaSlicer/pull/18276)
    When the Moonraker print host fell back to `print/start`, it dropped the plate index, so a multi-plate 3MF always printed its first plate. Fixes #15348.

* **The AMS slot dialog lists filaments on non-Bambu printer agents** by @ghzserg in [18259](https://github.com/OrcaSlicer/OrcaSlicer/pull/18259)
    Choosing the material for a slot on a printer agent other than Bambu Lab's offered an empty list, so no material could be set.

* **The Device tab keeps its printer when two agents share a host** by @bloodf in [17788](https://github.com/OrcaSlicer/OrcaSlicer/pull/17788)
    Switching a printer to another agent while both pointed at the same print host left the Device tab with no printer selected.

* **A custom camera stops when the Device tab is hidden** by @shauneccles in [18316](https://github.com/OrcaSlicer/OrcaSlicer/pull/18316)
    A custom camera stream kept running after you left the Device tab, using bandwidth and CPU until OrcaSlicer was closed.

* **The QIDI external spool is recognized on current firmware** by @RF47 in [18336](https://github.com/OrcaSlicer/OrcaSlicer/pull/18336)
    The external spool showed as an unknown filament in the print dialog on recent QIDI firmware and could not be matched to a preset.

* **QIDI Box slots match a filament's own preset** by @skylarmb in [17901](https://github.com/OrcaSlicer/OrcaSlicer/pull/17901)
    Syncing the QIDI Box picked a generic preset for a filament that has a profile of its own, so its real temperatures and flow were not used.

* **Toolchange retraction overrides unlock when retraction is zero** by @FartmanAndBurps in [18278](https://github.com/OrcaSlicer/OrcaSlicer/pull/18278)
    A filament's toolchange retraction overrides were grayed out whenever the printer's ordinary retraction length was 0, which is how direct drive toolchangers are set up. Fixes #18230.

# 🖨️ Printer & Filament Profiles

## New Filament Profiles

* **PrintaLot PLA Flex for Bambu Lab printers** by @sirjassam in [18110](https://github.com/OrcaSlicer/OrcaSlicer/pull/18110)
    Profiles across the Bambu Lab models and their nozzle variants.

* **PrintaLot PETG-CF for Bambu Lab printers and the QIDI Q2** by @sirjassam and @ianalexis in [18071](https://github.com/OrcaSlicer/OrcaSlicer/pull/18071) and [18149](https://github.com/OrcaSlicer/OrcaSlicer/pull/18149)
    Profiles for the Bambu Lab printers, and one for the QIDI Q2.

* **PrintaLot PP for Bambu Lab 0.4 mm printers** by @sirjassam in [18070](https://github.com/OrcaSlicer/OrcaSlicer/pull/18070) — profiles for the 0.4 mm nozzle variants.

* **PrintaLot Sensaflex, and TPS as a filament type** by @ianalexis in [18221](https://github.com/OrcaSlicer/OrcaSlicer/pull/18221)
    Sensaflex has profiles, and TPS is selectable as a filament type, so other TPS filaments can be set up as well.

## Profile Updates & Fixes

* **Prusa profiles match PrusaSlicer** by @raistlin7447 and @MhzDev in [17909](https://github.com/OrcaSlicer/OrcaSlicer/pull/17909), [18151](https://github.com/OrcaSlicer/OrcaSlicer/pull/18151), [18254](https://github.com/OrcaSlicer/OrcaSlicer/pull/18254) and [18331](https://github.com/OrcaSlicer/OrcaSlicer/pull/18331)
    The MK4S filament presets and the MK4 MMU3 presets were brought in line with Prusa's official profiles. Prusa filaments used a 45 °C bed on **Textured PEI Plate**, which is not what PrusaSlicer uses, and several other bed temperatures did not match either. The Prusa MINI now has its own **Generic ABS** and **Generic PETG** presets instead of inheriting temperatures meant for the larger machines.

* **The Sovol Zero start purge stays on the bed** by @rpcyan586 in [18360](https://github.com/OrcaSlicer/OrcaSlicer/pull/18360)
    With an object placed near the right edge, the start purge line ran off the right side of the bed. The purge is now kept inside the printable area for all five nozzle sizes. Prints whose purge already fitted produce the same G-code.

* **The Snapmaker U1's generic 0.2 mm filaments use 0.2 mm flow limits** by @lablans in [17760](https://github.com/OrcaSlicer/OrcaSlicer/pull/17760)
    The generic 0.2 mm nozzle filament profiles carried the volumetric speed limits of the 0.4 mm nozzle, so the slicer allowed flow the 0.2 mm nozzle cannot deliver.

* **The QIDI Q2 passes the chamber temperature to PRINT_START** by @ianalexis in [18157](https://github.com/OrcaSlicer/OrcaSlicer/pull/18157) — the filament's **Chamber temperature** had no effect on a Q2, because the profile never passed it to the printer's start macro.

# 🗪 Localization

* Translation catalogs refreshed for 2.5.4, by @raistlin7447 in [709d84e](https://github.com/OrcaSlicer/OrcaSlicer/commit/709d84e77377f1c22d0b89556f25b2186e9f06c2)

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
