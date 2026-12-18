# Overhang Speed

- [Slow down for overhang](#slow-down-for-overhang)
    - [Slow down for curled perimeters](#slow-down-for-curled-perimeters)
    - [Allow overhang speeds above wall speed](#allow-overhang-speeds-above-wall-speed)
    - [Speed](#speed)
- [Bridge speed](#bridge-speed)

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
> For example, when the perimeters are 100% overhanging, with no wall supporting them from underneath, the 75–100% [overhang speed](#speed) will be applied, capped at the external [bridge speed](#bridge-speed).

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

- Bridges and overhang walls, which print at the [bridge speed](#bridge-speed), and walls with nothing under them at all.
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
[Variables](built_in_placeholders_variables): `overhang_0_4_speed`, `overhang_1_4_speed`, `overhang_2_4_speed`, `overhang_3_4_speed`, `overhang_4_4_speed`.  
[Type](option_type#list-types): `Float or Percentage list`.  
[CLI Example](cli_mode#setting-overrides): `--overhang-0-4-speed=20%` (same pattern for the other variables above).  

> [!IMPORTANT]
> NEW FEATURE: **0–10% overhang speed**  
> Available in: [Nightly builds](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/nightly-builds).

These are the target speeds for walls that overhang the layer below, by how much of their [line width](quality_settings_line_width) overhangs.  
Each field is labelled with an overhang range. Across that range, the speed blends linearly from the speed before it, and the field's speed is reached at the top of the range:

| Field | Blends from | Reached at |
| --- | --- | --- |
| 0–10% | the wall speed, past the slicing inaccuracy | 10% |
| 10–25% | the 0–10% speed, or the wall speed if it is 0 | 25% |
| 25–50% | the 10–25% speed | 50% |
| 50–75% | the 25–50% speed | 75% |
| 75–100% | the 50–75% speed | 87% |

The 0–10% speed is off by default (0): walls that overhang less than 10% then print at the wall speed.  
When it is set, its blend starts past the slicing inaccuracy, the [Resolution](quality_settings_precision#resolution) plus 0.0025 mm. With the [Arachne](quality_settings_wall_generator#arachne) wall generator, the [Maximum wall deviation](quality_settings_wall_generator#maximum-wall-deviation) replaces the Resolution if it is larger. A wall that reads as slightly overhanging only because it and the layer below were simplified keeps its speed. If this inaccuracy reaches 10% of the line width, the speed changes straight to the 0–10% speed at 10%.

Above 87%, the 75–100% speed holds up to 100% while [Slow down for curled perimeters](#slow-down-for-curled-perimeters) is enabled. Otherwise, the speed blends into the external [bridge speed](#bridge-speed) at 100%. At 100%, the speed is never above the wall speed, so a 75–100% speed above the wall speed blends back down over this last range.

If expressed as a percentage, the speed is calculated from the [outer wall speed](speed_settings_other_layers_speed#outer-wall) for outer walls and from the [inner wall speed](speed_settings_other_layers_speed#inner-wall) for inner walls, after the filament's volumetric speed limits and, on [scarf joint seams](quality_settings_seam#scarf-joint-seam), the scarf joint speed.  
A speed above the wall speed prints faster only with [Allow overhang speeds above wall speed](#allow-overhang-speeds-above-wall-speed) enabled. Otherwise, the wall prints at the wall speed over that range.

> [!NOTE]
> For the fields from 10–25% on, a speed of 0 keeps the wall speed at that point, so the speed blends toward the wall speed there instead of slowing down. The speeds on either side can still change it in between.  
> Earlier versions label these fields 10%, 25%, 50% and 75%, the start of each range, and have no 0–10% field.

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

When [Slow down for overhang](#slow-down-for-overhang) is enabled and [Slow down for curled perimeters](#slow-down-for-curled-perimeters) is disabled, the external bridge speed also applies to overhang walls supported by less than 13% of their line width: their speed blends from the 75–100% [overhang speed](#speed) to the external bridge speed as the support drops to 0%.
