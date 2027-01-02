# Support Advanced

- [Z distance](#z-distance)
- [Support wall loops](#support-wall-loops)
- [Base Pattern](#base-pattern)
    - [Base pattern spacing](#base-pattern-spacing)
- [Pattern angle](#pattern-angle)
- [Interface layers](#interface-layers)
- [Interface pattern](#interface-pattern)
- [Interface spacing](#interface-spacing)
- [Normal support expansion](#normal-support-expansion)
- [Support/object XY distance](#supportobject-xy-distance)
- [Support/object first layer gap](#supportobject-first-layer-gap)
- [Don't support bridges](#dont-support-bridges)
- [Max bridge length](#max-bridge-length)
- [Independent support layer height](#independent-support-layer-height)

## Z distance

[Mode](option_mode): `Advanced`.  
[Variables](built_in_placeholders_variables): `support_top_z_distance`, `support_bottom_z_distance`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--support-top-z-distance=1` (same pattern for the other variables above).  
The Z gap between the support and the object: **Top Z distance** is the gap between the top of the support and the overhang above it, and **Bottom Z distance** the gap between the object and a support standing on it. Both are rounded to a multiple of the layer height unless [Independent support layer height](#independent-support-layer-height) is enabled.

A Top Z distance of `0` is meant for soluble supports. In that case, Bottom Z distance is also ignored when there are bottom interface layers, and the support is printed in direct contact with the object.

## Support wall loops

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `tree_support_wall_count`.  
[Type](option_type#integer-float-percentage): `Integer`.  
[CLI Example](cli_mode#setting-overrides): `--tree-support-wall-count=1`.  
This setting specifies the number of support walls, from 0 to 2. 0 means auto.

## Base Pattern

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `support_base_pattern`.  
[Type](option_type#choice): `Choice`.  
[Options](option_type#choice): `default, rectilinear, rectilinear-grid, honeycomb, lightning, hollow`.  
[CLI Example](cli_mode#setting-overrides): `--support-base-pattern=default`.  
Line pattern for the base of the support.

`Default` depends on the support type: normal supports use `Rectilinear`, and tree supports are left `Hollow`, with only the branch walls printed. With the [Tree Hybrid](support_settings_support#tree-hybrid) style, `Default` fills the parts printed as normal support with `Rectilinear` and leaves the branches hollow, while choosing `Rectilinear` fills the branches too.

> [!IMPORTANT]
> NEW FEATURE: **Inner trees in hollow Organic supports**  
> Available in: [Nightly builds](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/nightly-builds).

With the [Organic](support_settings_support#organic) style:

- `Default` and `Hollow` print only the walls of the branches where that is enough. Where an interface or a wall higher up would hang over the empty inside of a branch, thin inner trees grow inside it to hold that part.
- The other patterns fill the branches with lines, which hold what is above them, so no inner trees are needed. `Lightning` is not supported by this style: OrcaSlicer shows a warning and prints `Rectilinear` instead.

One layer of a support with thick branches, with each kind of base. The small rings in the hollow base are inner trees:

| Hollow (Default) | Filled (Rectilinear) |
| --- | --- |
| ![support-organic-base-hollow](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/support/support-organic-base-hollow.png?raw=true) | ![support-organic-base-filled](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/support/support-organic-base-filled.png?raw=true) |

### Base pattern spacing

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `support_base_pattern_spacing`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--support-base-pattern-spacing=1`.  
Spacing between support lines.

A hollow [Organic](support_settings_support#organic) support has no such lines. The setting is therefore disabled for this style when the [Base Pattern](#base-pattern) is `Default` or `Hollow`, unless a [raft](support_settings_raft) is used, whose base layers need the spacing.

## Pattern angle

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `support_angle`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--support-angle=1`.  
Use this setting to rotate the support pattern on the horizontal plane.

## Interface layers

[Mode](option_mode): `Advanced`.  
[Variables](built_in_placeholders_variables): `support_interface_top_layers`, `support_interface_bottom_layers`.  
[Type](option_type#integer-float-percentage): `Integer`.  
[CLI Example](cli_mode#setting-overrides): `--support-interface-top-layers=1` (same pattern for the other variables above).  
The number of interface layers.

The number you set is the total thickness of the dense interface, counted in printed layers and including the layer that faces the model. Set `1` and you get a single dense layer; set `3` and you get three. More layers give a flatter, better supported surface but take longer to print and are harder to peel off.

The top and bottom interfaces are set separately:

- **Top interface layers** (`support_interface_top_layers`) are the layers printed under an overhang, below the [Z distance](#z-distance) gap. These are the ones that determine the finish of the supported surface. With the [Organic](support_settings_support#organic) style, a branch that holds a small spot on its own gets them at its tip as well.
- **Bottom interface layers** (`support_interface_bottom_layers`) are the layers printed where a support lands on top of the model, protecting that surface from the support body. `Same as top` reuses the top value. You can use bottom interfaces on their own, with top interface layers set to `0`.

With both set to `0` there is no interface at all: the support prints all the way through with the [Base Pattern](#base-pattern), which is fastest and easiest to remove but leaves the roughest overhangs.

> [!TIP]
> When the interface has its own filament assigned, this number also decides how the layers are shared between the two materials. See [Interface filament transitions](support_settings_filament#interface-filament-transitions).

## Interface pattern

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `support_interface_pattern`.  
[Type](option_type#choice): `Choice`.  
[Options](option_type#choice): `auto, rectilinear, concentric, spiralinset, rectilinear_interlaced, grid`.  
[CLI Example](cli_mode#setting-overrides): `--support-interface-pattern=auto`.  
The pattern used for the support interface.

Each option lays the interface lines out differently, and all of them are measured from [Pattern angle](#pattern-angle), so rotating that rotates the interface with it. The same rules apply to normal and tree supports.

| Option | What you get |
| --- | --- |
| `Default` | Straight lines crossing the support at 90° to Pattern angle. Switches to concentric loops when the interface touches the model, which is the usual case for soluble supports. |
| `Rectilinear` | Straight lines at 90° to Pattern angle. With the [Snug](support_settings_support#snug) style they are rotated a further 45°. |
| `Concentric` | Loops following the outline of the interface, which peel off in one piece and leave no line ends on the surface. |
| `Spiral Inset` | Like `Concentric`, but the loops are joined into a continuous [spiral](strength_settings_patterns#spiral-inset), so the nozzle steps from one ring to the next without stopping. |
| `Rectilinear Interlaced` | Straight lines that swing 45° one way then the other on each successive layer, so the layers cross instead of stacking. This ties the interface together and makes it stiffer under the overhang. |
| `Grid` | Straight lines crossing in a grid on every layer: one set runs along Pattern angle, in line with the [Base Pattern](#base-pattern) below, and the other at 90° to it. |

If [Interface spacing](#interface-spacing) is wide enough that the interface is no longer solid, `Default` and `Rectilinear` switch to the base support pattern so that the sparse lines still anchor to each other.

> [!NOTE]
> With the [Organic](support_settings_support#organic) style, the interface leaves out the parts of an overhang that are narrower than about one line, such as thin arms and sharp tips. This applies to loops and to straight lines. If an overhang has long parts that thin, set the [Interface spacing](#interface-spacing) to `0`: OrcaSlicer then checks that the interface covers them, and where it cannot, it holds that overhang with separate branch tips instead.

## Interface spacing

[Mode](option_mode): `Advanced`.  
[Variables](built_in_placeholders_variables): `support_interface_spacing`, `support_bottom_interface_spacing`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--support-interface-spacing=1` (same pattern for the other variables above).  
Spacing of interface lines. Zero means solid interface.

The top (`support_interface_spacing`) and bottom (`support_bottom_interface_spacing`) values are set separately and neither one affects the other, so a bottom interface keeps the spacing you gave it even if you have turned top interfaces off.

When [Support ironing](support_settings_ironing) is enabled, the top interface is always printed solid and the top value is ignored.

## Normal support expansion

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `support_expansion`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--support-expansion=1`.  
Expand (+) or shrink (-) the horizontal span of normal support.

## Support/object XY distance

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `support_object_xy_distance`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--support-object-xy-distance=1`.  
XY separation between an object and its support.

## Support/object first layer gap

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `support_object_first_layer_gap`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--support-object-first-layer-gap=1`.  
XY separation between an object and its support at the first layer.

> [!IMPORTANT]
> NEW FEATURE: **Organic supports next to the first layer gap**  
> Available in: [Nightly builds](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/nightly-builds).

With the [Organic](support_settings_support#organic) style, the support above the first layer closes this gap gradually over the next layers, so that it does not start in the air next to the model. A branch that stands completely inside the gap, for example in a narrow hole, keeps its base there even though it is closer to the model than the gap.

## Don't support bridges

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `bridge_no_support`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--bridge-no-support=1`.  
Don't support bridge areas, which would otherwise make the support very large. Bridges can usually be printed directly without support if they are not very long.

This option is only shown for normal supports. Tree supports use [Max bridge length](#max-bridge-length) instead.

## Max bridge length

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `max_bridge_length`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--max-bridge-length=1`.  
The longest bridge that tree supports leave unsupported. It replaces [Don't support bridges](#dont-support-bridges) for every tree style, including Organic. Bridges up to this length that are anchored at both ends are printed without support, and longer ones are supported along their whole length. `0` supports all bridges, and a very large value leaves every bridge unsupported.

With the Tree Slim, Tree Strong and Tree Hybrid styles, the branch tips placed inside an overhang are also spaced at least half this length apart, so a value above twice [Branch Distance](support_settings_tree#branch-distance) spreads them further apart.

## Independent support layer height

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `independent_support_layer_height`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--independent-support-layer-height=1`.  
Support layers use a layer height independent of the object layers. This allows a custom Z gap and saves print time. This option is ignored when a prime tower is printed, unless [No sparse layers](multimaterial_settings_prime_tower#no-sparse-layers) is on and the [Wipe Tower](multimaterial_settings_filament_for_features#wipe-tower) filament is left on `Default`, and it is not available with the Organic tree support style.

Turning this on changes the height of the support layers, not their number: you still get exactly the [Interface layers](#interface-layers) you asked for, including with the `Tree Slim`, `Tree Strong` and `Tree Hybrid` styles.
