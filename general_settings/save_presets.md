# Save Presets

When you change a printer, filament or process preset, you can save the result as your own preset. This page explains what OrcaSlicer saves in it, and how to choose which settings a profile update can change.

- [Save a Preset](#save-a-preset)
- [What a Preset Stores](#what-a-preset-stores)
- [Keep Inherited Values](#keep-inherited-values)
- [Detach from Parent](#detach-from-parent)
- [Which One to Use](#which-one-to-use)

## Save a Preset

Click the save icon next to the preset list, type a name and choose where to save it:

- **User Preset:** Available in all your projects. See [User Profiles](user_profiles) for where these presets are stored.
- **Preset Inside Project:** Saved only in the current project.

![save_preset](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/GUI/save_preset.png?raw=true)

## What a Preset Stores

A preset made from a system preset stays linked to it. The system preset is its **parent**. Your preset stores only the settings that differ from the parent, and reads the rest from it.

This way your preset gets the improvements of each profile update, and the settings you changed stay as you left them.

A setting that has the same value as the parent is not stored, even if you chose that value on purpose. If an update changes it in the parent, it also changes in your preset. Use [Keep Inherited Values](#keep-inherited-values) to prevent this.

## Keep Inherited Values

This button of the save dialog lets you choose settings that stay as they are when the parent changes. The number on it is how many settings are kept now. It is shown in every [mode](option_mode), for presets that have a parent.

1. Click `Keep inherited values`.
2. Tick the settings to keep. The list shows the ones that match the parent, with their current values. Settings that already differ are not listed because they are always kept.
3. Click `OK` and save the preset.

![keep_inherited_values](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/GUI/keep_inherited_values.png?raw=true)

To let a setting follow the parent again, save the preset with that setting unticked.

For example, this is what happens to a preset that keeps only `Reduce infill retraction` when an update changes three settings of its parent:

| Setting | Parent before | Parent after | Your preset after |
|---|---|---|---|
| Reduce infill retraction (kept) | On | Off | On |
| Wall loops | 3 | 5 | 5 |
| Seam position | Aligned | Back | Back |

Kept settings belong to one preset, so choose them in each preset that needs them. They are included when you sync your presets or save a project.

> [!NOTE]
> Filament overrides that are turned off can't be kept.

> [!WARNING]
> OrcaSlicer versions without this option read these presets correctly, but if you save the preset there, its kept settings follow the parent again.

## Detach from Parent

`Detach from parent` copies every value into your preset and removes the link. Profile updates no longer change anything in it, including fixes and improvements.

It is shown in Developer [mode](option_mode), or in any mode after you tick every setting in `Keep inherited values`. The name of the parent is shown below it.

![detach_from_parent](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/GUI/detach_from_parent.png?raw=true)

> [!WARNING]
> Presets that are compatible only with the parent may not be available for a detached preset. For example, a detached printer may lose the filaments and processes made for the original one.

## Which One to Use

| You want | Use |
|---|---|
| To get every profile update, except in the settings you changed | Save the preset normally |
| To also protect some values that match the parent | [Keep Inherited Values](#keep-inherited-values) |
| A preset that no update can change | [Detach from Parent](#detach-from-parent) |
