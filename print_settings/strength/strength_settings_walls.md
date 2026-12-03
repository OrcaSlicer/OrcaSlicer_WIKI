# Walls

In 3D printing, "walls" refer to the outer layers of a printed object that provide its shape and structural integrity.  
Adjusting wall settings can significantly affect layer adhesion, strength, appearance and print time of your model.

![walls](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/walls/walls.png?raw=true)

- [Wall loops](#wall-loops)
- [Wall thickness transition](#wall-thickness-transition)
- [Wall transition taper ratio](#wall-transition-taper-ratio)
- [Alternate extra wall](#alternate-extra-wall)
- [Detect thin wall](#detect-thin-wall)

> [!TIP]
> <strong class="orca-video-title">Recommended</strong>
>
> <span class="orca-video-description">Advanced tips on improving strength.</span>
>
> <div class="orca-video-embed">
>   <a class="orca-video-poster-link" href="https://www.youtube.com/watch?v=c7CI6yBTKMc" aria-label="Watch advanced strength tips video by Maker's Muse">
>     <img alt="makers-muse-walls-strength" src="https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/video/makers-muse-walls-strength.png?raw=true">
>   </a>
> </div>
>
> <span class="orca-video-credit">Video by <strong>Maker's Muse</strong>, with consent.</span>

## Wall loops

[Mode](option_mode): `Simple`.  
[Variable](built_in_placeholders_variables): `wall_loops`.  
[Type](option_type#integer-float-percentage): `Integer`.  
[CLI Example](cli_mode#setting-overrides): `--wall-loops=1`.  
"Wall loops" is the number of walls printed on each layer.  
Increasing the wall loops will:

- Enhance:
    - Layer adhesion
    - Strength
    - Rigidity
- Reduce infill ghosting
- Increase print time

## Wall thickness transition

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `wall_thickness_transition`.  
[Type](option_type#choice): `Choice`.  
[Options](option_type#choice): `default, taper`.  
[CLI Example](cli_mode#setting-overrides): `--wall-thickness-transition=default`.  
A modifier can set a different number of [wall loops](#wall-loops) from the part it changes. This option sets how the wall thickness changes at the edge of the modifier.

- **Default (full modifier loop)**: The modifier gets its own full wall loops around its outline, including the part of the outline inside the part. The wall count changes in one step.
- **Tapered wall (no inner loops)**: The modifier has no wall loops of its own inside the part; it shares the walls of the part. The wall thickness changes gradually, from the part's to the modifier's, over a taper just outside the modifier. The length of the taper is set by the [Wall transition taper ratio](#wall-transition-taper-ratio).

Choose Tapered wall to make an area stronger or lighter without a sudden change in stiffness at its edge. It also leaves no closed walls and no seam along the outline of the modifier.

A part with 2 walls and a modifier over its left end that sets 5 walls:

- **Default (full modifier loop)**: a wall loop runs across the part at the edge of the modifier.

  ![wall-thickness-transition-default](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/walls/wall-thickness-transition-default.png?raw=true)

- **Tapered wall (no inner loops)**: the walls run on without a break, and the extra walls end one at a time.

  ![wall-thickness-transition-tapered](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/walls/wall-thickness-transition-tapered.png?raw=true)

> [!IMPORTANT]
> NEW FEATURE: **Tapered wall thickness transition**  
> Available in: [Nightly builds](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/nightly-builds).

Where to set it:

- This option is shown only when a **mesh modifier** is selected.
- It has no effect in the process settings or the object settings, on parts, or on painted modifiers.
- A nested modifier does not inherit it. Set it on each modifier that needs it.

Requirements for Tapered wall:

- The [wall generator](quality_settings_wall_generator) must be [Arachne](quality_settings_wall_generator#arachne). With Classic, the modifier uses Default (full modifier loop) and OrcaSlicer shows a warning.
- It cannot be used with Spiral vase. OrcaSlicer shows an error.
- It cannot be combined with [Alternate extra wall](#alternate-extra-wall) (with sparse infill) or Extra perimeters on overhangs, on the modifier or its part. With either on, the modifier uses Default (full modifier loop) and OrcaSlicer shows a warning.
- The other wall settings of the modifier must match the settings of the part. Otherwise the modifier uses Default (full modifier loop) and OrcaSlicer shows a warning. Only one wall on top surfaces and One wall threshold may be different.

Only one wall on top surfaces also applies to a tapered wall: the top surface gets one wall, and the taper continues on the layers below it.

Limits of Tapered wall:

- **Height ranges**: a height range cannot define a taper; only a mesh modifier can. If a modifier spans height ranges with different wall settings, it uses Default (full modifier loop) and OrcaSlicer shows a warning.
    - Where a taper reaches a height range that its modifier is not in, it stops there without a warning if the wall count of the part is different or extra walls are on in that range.
- **Negative volumes**: the walls around a hole or cut made by a negative volume keep the wall count of the part, also inside the modifier. The walls of the part around another modifier that has walls of its own do the same. OrcaSlicer shows a warning when either is within reach of a taper.

## Wall transition taper ratio

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `wall_transition_taper_ratio`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--wall-transition-taper-ratio=20`.  
This option is used by the [Tapered wall](#wall-thickness-transition) transition. It sets the length of the taper for each 1 mm of change in wall thickness. The unit is mm of taper per mm of wall thickness. The default is 20.

For example, a part has 0.45 mm walls and a modifier changes the count from 2 walls to 5 walls. The wall thickness changes by 3 x 0.45 = 1.35 mm. With a ratio of 20, the taper is 1.35 x 20 = 27 mm long.

- **Higher values** make a longer and gentler taper. The change in stiffness is spread over a larger area, but the walls change in a larger area around the modifier.
- **Lower values** make a shorter taper that stays close to the modifier.
- **0** keeps the step, as with Default (full modifier loop). The wall count changes in one step at the edge of the modifier, and OrcaSlicer shows a warning.

> [!NOTE]
> Very large values make slicing slower, because the taper covers more of the part.

## Alternate extra wall

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `alternate_extra_wall`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--alternate-extra-wall=1`.  
This setting adds an extra wall to every other layer. This way the infill gets wedged vertically between the walls, resulting in stronger prints.  
This option doesn't work well when Ensure vertical shell thickness is set to **All**; when both are enabled, OrcaSlicer offers to change it to **Moderate**.  

> [!WARNING]
> It's not recommended to use this option with:
>
> - [Lightning infill](strength_settings_patterns#lightning) as there is limited infill to anchor the extra perimeters to.
> - **[Ensure vertical shell thickness: All](strength_settings_advanced#ensure-vertical-shell-thickness)**

## Detect thin wall

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `detect_thin_wall`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--detect-thin-wall=1`.  
By default, walls are printed as closed loops. When a wall is too thin to contain two line widths, enabling "Detect thin walls" prints it as a single extrusion line.  
Thin walls printed this way may have reduced surface quality and strength because they are not closed loops.

> [!TIP]
> It is usually recommended to use the [Arachne wall generator](quality_settings_wall_generator#arachne), which disables "Detect thin walls" because it uses a different approach to wall generation.

- In small details, it can generate features that wouldn't be possible with traditional wall generation methods.  
  ![walls-small-detect-thin-off](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/walls/walls-small-detect-thin-off.png?raw=true)
  ![walls-small-detect-thin-on](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/walls/walls-small-detect-thin-on.png?raw=true)
- In large prints, it can generate defects more easily due to the reduced wall thickness.
  ![walls-big-detect-thin-off-on](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/walls/walls-big-detect-thin-off-on.png?raw=true)
