# Overhang Speed

- [Slow down for overhang](#slow-down-for-overhang)
    - [Slow down for curled perimeters](#slow-down-for-curled-perimeters)
    - [Allow overhang speeds above wall speed](#allow-overhang-speeds-above-wall-speed)
    - [Speed](#speed)
- [Bridge speed](#bridge-speed)
- [Overhang speed model](#overhang-speed-model)
    - [Editing the curve](#editing-the-curve)

## Slow down for overhang

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `enable_overhang_speed`.  
[Type](option_type#list-types): `Boolean list`.  
[CLI Example](cli_mode#setting-overrides): `--enable-overhang-speed=1`.  
Enable this option to slow printing down for different overhang degrees.
This can help improve print quality and reduce issues like sagging.  
With [Allow overhang speeds above wall speed](#allow-overhang-speeds-above-wall-speed) enabled, the [overhang speeds](#speed) can also print walls faster.

### Slow down for curled perimeters

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `slowdown_for_curled_perimeters`.  
[Type](option_type#list-types): `Boolean list`.  
[CLI Example](cli_mode#setting-overrides): `--slowdown-for-curled-perimeters=1`.  
Enable this option to slow down printing in areas where perimeters may have curled upwards.  
For example, additional slowdown will be applied when printing overhangs on sharp corners like the front of the Benchy hull, reducing curling which compounds over multiple layers.

![slow-down-for-curled-perimeters](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/speed/slow-down-for-curled-perimeters.png?raw=true)

It is generally recommended to have this option switched on unless your printer cooling is powerful enough or the print speed is slow enough that perimeter curling does not happen.  
If printing with a high external perimeter speed, this parameter may introduce wall artifacts when slowing down, due to the potentially large variance in print speeds causing the extruder to be unable to keep up with the requested flow change.  
Root cause of these artifacts is most likely PA tuning being slightly off, especially when combined with a high PA smooth time.

> [!TIP]
> When enabling this option:
>
> 1. For Klipper machines: Reduce Pressure Advance smooth time to 0.015 - 0.02 so the extruder reacts quickly to the speed changes.
> 2. Increase the minimum print speeds to limit the magnitude of the slowdown and reduce the variance between fast and slow segments.
> 3. If artifacts still appear, enable [Extrusion rate smoothing](speed_settings_advanced) to further smooth the flow transitions.

> [!NOTE]
> When this option is enabled, overhang perimeters are treated like overhangs, meaning the overhang speed is applied even if the overhanging perimeter is part of a bridge.  
> For example, when the perimeters are 100% overhanging, with no wall supporting them from underneath, the 75–87% [overhang speed](#speed) will be applied, capped at the external [bridge speed](#bridge-speed).  
> If the 100% overhang speed is set, such a perimeter prints at that speed instead when it is not a straight line, capped at the 75–87% speed.  
> An [overhang speed model](#overhang-speed-model) that is enabled and not empty sets these speeds instead, without that cap.

### Allow overhang speeds above wall speed

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `allow_overhang_speedup`.  
[Type](option_type#list-types): `Boolean list`.  
[CLI Example](cli_mode#setting-overrides): `--allow-overhang-speedup=1`.  

> [!IMPORTANT]
> NEW FEATURE: **Overhang speeds above the wall speed**  
> Available in: [Nightly builds](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/nightly-builds).

Enable this option to print overhanging outer and inner walls faster when their [overhang speed](#speed) is set above the wall speed.  
When it is disabled, an overhang speed above the wall speed prints at the wall speed: overhangs only ever slow a wall down. This is the default, so existing profiles and projects print as before.

A sped-up wall is still limited by the filament's [Max volumetric speed](material_volumetric_speed_limitation#max-volumetric-speed), and an outer wall also by its [Max external volumetric speed](material_volumetric_speed_limitation#max-external-volumetric-speed). The [layer cooling slowdown](material_cooling#slow-printing-down-for-better-layer-cooling) still applies, and [Slow down for curled perimeters](#slow-down-for-curled-perimeters) still slows the wall down where it predicts curling.

Only walls printed at the wall speed itself are sped up. These keep their own speed:

- Bridges and overhang walls, which print at the [bridge speed](#bridge-speed) or the 100% overhang speed, and, unless the [overhang speed model](#overhang-speed-model) is in use, walls with nothing under them at all.
- Walls whose speed other settings change: [Scarf joint seams](quality_settings_seam#scarf-joint-seam), [Small perimeters](speed_settings_other_layers_speed#small-perimeters), [Number of slow layers](speed_settings_initial_layer_speed#number-of-slow-layers) and [Resonance avoidance](printer_motion_ability#resonance-avoidance).

> [!NOTE]
> [Resonance avoidance](printer_motion_ability#resonance-avoidance) changes only the outer wall's own speed, not its overhang speeds.
>
> - An outer wall speed inside its range moves to the range's minimum or maximum, and the wall is then not sped up at all: its overhangs print no faster than the moved speed. For example, with a 40–90 mm/s range, a 50 mm/s outer wall prints at 40 mm/s, overhangs included, even with a 0–10% speed of 100 mm/s.
> - An outer wall speed outside the range is sped up as usual. From below the range, its overhangs can then print at speeds inside it, as overhang slowdowns from a wall above the range can.

For example, a duck model with a 45 mm/s outer wall and a 0–10% speed of 72 mm/s, as the Preview's Speed view shows it.  
With this option disabled, the whole outer wall prints at 45 mm/s:

![overhang-speedup-off](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/speed/overhang-speedup-off.png?raw=true)

With it enabled, the outer wall speeds up to 72 mm/s where it starts to overhang: under the beak, under the wing and around the bottom of the body. The legend's scale now reaches 72 mm/s, so the rest of the wall, still at 45 mm/s, shows light green instead of yellow:

![overhang-speedup-on](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/speed/overhang-speedup-on.png?raw=true)

> [!TIP]
> With very thin layers, below about 0.08 mm, the nozzle reheats an overhanging edge for longer and it can curl up even on small overhangs. Printing those overhangs faster than the wall, for example with the [0–10% and 10–25% speeds](#speed) above the outer wall speed, can reduce that curling.

### Speed

[Mode](option_mode): `Advanced`.  
[Variables](built_in_placeholders_variables): `overhang_0_4_speed`, `overhang_1_4_speed`, `overhang_2_4_speed`, `overhang_3_4_speed`, `overhang_4_4_speed`, `overhang_totally_speed`.  
[Type](option_type#list-types): `Float or Percentage list`.  
[CLI Example](cli_mode#setting-overrides): `--overhang-0-4-speed=20%` (same pattern for the other variables above).  

> [!IMPORTANT]
> NEW FEATURE: **0–10% and 100% overhang speeds**  
> Available in: [Nightly builds](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/nightly-builds).

These are the target speeds for walls that overhang the layer below, by how much of their [line width](quality_settings_line_width) overhangs. An [overhang speed model](#overhang-speed-model) that is enabled and not empty sets these speeds instead.  
Each field up to 75–87% is labelled with an overhang range. Across that range, the speed blends linearly from the speed before it, and the field's speed is reached at the top of the range:

| Field | Blends from | Reached at |
| --- | --- | --- |
| 0–10% | the wall speed, past the slicing inaccuracy | 10% |
| 10–25% | the 0–10% speed, or the wall speed if it is 0 | 25% |
| 25–50% | the 10–25% speed | 50% |
| 50–75% | the 25–50% speed | 75% |
| 75–87% | the 50–75% speed | 87% |

The 0–10% speed is off by default (0): walls that overhang less than 10% then print at the wall speed.  
When it is set, its blend starts past the slicing inaccuracy, the [Resolution](quality_settings_precision#resolution) plus 0.0025 mm. With the [Arachne](quality_settings_wall_generator#arachne) wall generator, the [Maximum wall deviation](quality_settings_wall_generator#maximum-wall-deviation) replaces the Resolution if it is larger. A wall that reads as slightly overhanging only because it and the layer below were simplified keeps its speed. If this inaccuracy reaches 10% of the line width, the speed changes straight to the 0–10% speed at 10%.

Above 87%, the 75–87% speed holds up to 100% while [Slow down for curled perimeters](#slow-down-for-curled-perimeters) is enabled. Otherwise, the speed blends into the external [bridge speed](#bridge-speed) at 100%. At 100%, the speed is never above the wall speed, so a 75–87% speed above the wall speed blends back down over this last range. An [overhang speed model](#overhang-speed-model) in use has its own speeds there.

The 100% speed is for overhang walls with nothing under them at all, and needs [Detect overhang wall](quality_settings_overhangs#detect-overhang-wall) enabled. One that is not a straight line prints at it along its whole length, because nothing holds it up and it can curl at the bridge speed. A straight one is the edge of a bridge and keeps the external bridge speed.  
It is at most the inner wall speed, and with [Slow down for curled perimeters](#slow-down-for-curled-perimeters) enabled at most the 75–87% speed.  
It is off by default (0): these walls then print at the external bridge speed, or with Slow down for curled perimeters enabled at the 75–87% speed if that is lower.

If expressed as a percentage, the speed is calculated from the [outer wall speed](speed_settings_other_layers_speed#outer-wall) for outer walls and from the [inner wall speed](speed_settings_other_layers_speed#inner-wall) for inner walls and overhang walls, after the filament's volumetric speed limits and, on [scarf joint seams](quality_settings_seam#scarf-joint-seam), the scarf joint speed.  
A speed above the wall speed prints faster only with [Allow overhang speeds above wall speed](#allow-overhang-speeds-above-wall-speed) enabled. Otherwise, the wall prints at the wall speed over that range.

> [!NOTE]
> For the fields from 10–25% to 75–87%, a speed of 0 keeps the wall speed at that point, so the speed blends toward the wall speed there instead of slowing down. The speeds on either side can still change it in between.  
> Earlier versions label these fields 10%, 25%, 50% and 75%, the start of each range, and have no 0–10% and 100% fields.

## Bridge speed

[Mode](option_mode): `Advanced`.  
[Variables](built_in_placeholders_variables): `bridge_speed`, `internal_bridge_speed`, `bridge_volumetric_flow`, `internal_bridge_volumetric_flow`, `wave_bridge_speed`.  
[Type](option_type): `bridge_speed` (Float list), `internal_bridge_speed` (Float or Percentage list), `bridge_volumetric_flow` (Float or Percentage list), `internal_bridge_volumetric_flow` (Float or Percentage list), `wave_bridge_speed` (Float or Percentage list).  
[CLI Example](cli_mode#setting-overrides): `--bridge-speed=1` (`bridge_speed` shown; other variables above follow their own type).  
Set speed for external and internal bridges.  
It's usually recommended to increase internal bridge speed to reduce print time, while external bridge speed should be reduced to improve print quality.  
The internal bridge speed can be set in mm/s or as a percentage of the external bridge speed (default 150%).  
With [Volumetric speeds](speed_settings_other_layers_speed#volumetric-speeds) enabled, both are set as volumetric speeds instead, 25% for external and 40% for internal bridges by default.  
The external bridge speed is also limited by the filament's [Max external volumetric speed](material_volumetric_speed_limitation#max-external-volumetric-speed).

The wave bridge speed is for the external bridges printed as [waves](quality_settings_bridging#waves), and only shows when a bridge can print that way. It can be set in mm/s (default 2 mm/s) or as a percentage of the external bridge speed, also with Volumetric speeds enabled. Each line of a wave has to cool before the next one holds on to it, so waves need a much lower speed than other bridges.

> [!IMPORTANT]
> NEW FEATURE: **Wave bridge speed**  
> Available in: [Nightly builds](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/nightly-builds).

When [Slow down for overhang](#slow-down-for-overhang) is enabled and [Slow down for curled perimeters](#slow-down-for-curled-perimeters) is disabled, the external bridge speed also applies to overhang walls supported by less than 13% of their line width: their speed blends from the 75–87% [overhang speed](#speed) to the external bridge speed as the support drops to 0%. Walls with no support at all that are not straight print at the 100% overhang speed instead if it is set.  
An [overhang speed model](#overhang-speed-model) in use sets the speed of all these walls, except that the straight edges of a bridge keep the bridge speed.

## Overhang speed model

[Mode](option_mode): `Expert`.  
[Variables](built_in_placeholders_variables): `enable_overhang_speed_model`, `overhang_speed_model`.  
[Type](option_type): `enable_overhang_speed_model` (Boolean list), `overhang_speed_model` (Text list).  
[CLI Example](cli_mode#setting-overrides): `--enable-overhang-speed-model=1` (`enable_overhang_speed_model` shown; other variables above follow their own type).  

> [!IMPORTANT]
> NEW FEATURE: **Overhang speed model**  
> Available in: [Nightly builds](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/nightly-builds).

Enable **Use speed model** to set the overhang speeds with a curve instead of the separate [overhang speeds](#speed).  
The curve gives the wall speed for each overhang, the part of the wall's [line width](quality_settings_line_width) that has nothing under it: from 0%, a fully supported wall, to 100%, a wall over nothing. Its points can go anywhere along it, so a range such as 0–10% can be tuned with several points.

**Use speed model** is shown in the Expert [mode](option_mode), below the [bridge speeds](#bridge-speed), while [Slow down for overhang](#slow-down-for-overhang) is enabled.  
Enabling it shows **Speed model**, the setting with the curve, and disables the separate overhang speeds in every mode.

![overhang-speed-model-set](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/speed/overhang-speed-model-set.png?raw=true)

The curve starts at the wall speed at 0% and passes smoothly through its points without overshooting them. Its last point is at 100%.  
Its speeds are all in mm/s or all in % of the wall speed. The wall speed is the [outer wall speed](speed_settings_other_layers_speed#outer-wall) for outer walls and for all the overhang walls described below, and the [inner wall speed](speed_settings_other_layers_speed#inner-wall) for inner walls, after the filament's volumetric speed limits and, on [scarf joint seams](quality_settings_seam#scarf-joint-seam), the scarf joint speed.  
A speed above the wall speed prints faster only with [Allow overhang speeds above wall speed](#allow-overhang-speeds-above-wall-speed) enabled. Otherwise, the wall prints at the wall speed over that range.

With Allow overhang speeds above wall speed enabled, the point at 100% can speed walls up like the other points.

With [Detect overhang wall](quality_settings_overhangs#detect-overhang-wall) enabled, a wall whose centerline lies more than half the nozzle diameter beyond the layer below, close to 100% overhang, is an overhang wall and never speeds up. When nothing at all supports it:

- One that is not a straight line prints at the curve's speed at 100% along its whole length, but not above the outer wall speed. The curve takes the place of the 100% [overhang speed](#speed) there.
- A straight one is the edge of a bridge and keeps the external [bridge speed](#bridge-speed). At its ends, the speed blends from the curve's last point before 100% to the bridge speed. With [Slow down for curled perimeters](#slow-down-for-curled-perimeters) enabled, it prints at the curve's speed at 100% if that is lower.

Bridges themselves print at their own speed along their whole length, with or without the model.

A wall that prints at another speed than the wall speed, because of [Small perimeters](speed_settings_other_layers_speed#small-perimeters) for example, starts from its own speed and blends into the curve past the [slicing inaccuracy](#editing-the-curve).

While the model is empty, the separate overhang speeds apply. Enabling **Use speed model** fills an empty model with the curve of these speeds:

- their speeds at 10%, 25%, 50%, 75% and 87%;
- at 100%, the 100% speed if it is set, otherwise the external bridge speed, but not above the wall speed, nor with [Slow down for curled perimeters](#slow-down-for-curled-perimeters) enabled above the 75–87% speed;
- if the 0–10% speed is set and the slicing inaccuracy is below 10%, the wall speed up to the edge of the inaccuracy, so that supported walls keep their speed.

This curve passes through the same speeds as the separate overhang speeds but blends between them smoothly instead of linearly, so walls between its points print at slightly different speeds. Disabling **Use speed model** again before the curve is changed or saved in the preset empties the model again.  
The model stays empty when these speeds, the bridge speed included, mix mm/s and % and there is no wall speed to convert them with. The separate overhang speeds apply then, although they can't be edited while the model is enabled.

> [!NOTE]
> The filled curve uses the outer wall speed for its points at the wall speed, in mm/s, and to convert speeds set in the other unit. An inner wall with another speed than the outer wall can therefore print at other speeds than with the separate overhang speeds. For example, with a 200 mm/s outer wall, a 300 mm/s inner wall and the 0–10% and 10–25% speeds unset, a curve in mm/s has 200 mm/s at 10% and 25%, so the inner wall slows down to 200 mm/s on small overhangs.  
> With [Volumetric speeds](speed_settings_other_layers_speed#volumetric-speeds) enabled, the outer wall speed used here, as in **Speed unit** below, and the bridge speed at 100% are their settings in mm/s, not the speeds their volumetric speeds give, so outer walls can differ too.

Each nozzle variant, such as each nozzle of a dual-nozzle printer, has its own curve. The model can also be set per object, in the **Objects** view of the process settings.

### Editing the curve

Click **Set ...** next to **Speed model** to open the editor. It works like the [Flow Compensation Model](quality_settings_wall_and_surfaces#flow-compensation-model) editor, see [Editing points](quality_settings_wall_and_surfaces#editing-points), [Navigating the graph](quality_settings_wall_and_surfaces#navigating-the-graph) and [Import, export and paste](quality_settings_wall_and_surfaces#import-export-and-paste).

![overhang-speed-model-editor](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/speed/overhang-speed-model-editor.png?raw=true)

In this editor:

- The first row, at 0%, is the wall speed: 100%, or the outer wall speed in mm/s. It is locked and isn't saved.
- **Speed unit** switches the speeds between % and mm/s and converts the points with the outer wall speed. It is disabled when there is no outer wall speed to convert with. Undo and redo restore the unit too.
- On printers with several nozzle variants, the buttons at the top left choose the variant whose curve the editor shows. **OK** saves the curves of all variants. Each curve has its own undo history.
- **Reset to defaults** loads the curve of the parent preset's separate overhang speeds, at the wall and bridge speeds of the settings being edited. It empties the table when that curve can't be converted to the editor's unit, without an outer wall speed.
- In an empty table, **Add point** inserts a flat curve at the wall speed, from 0% to 100%.
- The hatched area at the left of the graph is the slicing inaccuracy: the overhang a fully supported wall can read because the wall and the layer below are simplified. It is the [Resolution](quality_settings_precision#resolution) plus 0.0025 mm, or with the [Arachne](quality_settings_wall_generator#arachne) wall generator the [Maximum wall deviation](quality_settings_wall_generator#maximum-wall-deviation) plus 0.0025 mm if that is larger, as a part of the outer wall line width. The note above the graph gives its width. The curve's speeds in this area also apply to those supported walls.

The points must follow these rules:

- The curve has at least two points and at most 50, counting the one at 0%.
- The overhangs strictly increase from one point to the next, and the last one is 100%.
- The speeds are above 0 and at most 1000% or 2000 mm/s.
- All speeds are in the same unit.

Slicing prints a speed below 1 mm/s at 1 mm/s.

**Import CSV** and **Paste** replace the whole table. The point at 0% can be left out, because it is always the wall speed; if it is there, its speed must be the one the editor shows. Speeds are in the unit the editor shows, or in % when they end with `%`. With the editor in mm/s, this text pastes the curve in the picture above:

```text
10,200;25,200;50,50;75,30;87,10;100,50
```

A preset or project file keeps the curve as the same text, one line for each nozzle variant, always without the point at 0%:

```json
"overhang_speed_model": [
    "10,200;25,200;50,50;75,30;87,10;100,50"
]
```

While the model is in use, a curve that breaks the rules, written by hand for example, stops slicing before it starts, with an error that names its row in the editor's table. The error also names the object if the curve is set for an object or one of its parts, and the extruder and its nozzle variant if each nozzle has a curve of its own. The curves of all the printer's nozzles with the model on are checked, including those of nozzles the plate does not use.
