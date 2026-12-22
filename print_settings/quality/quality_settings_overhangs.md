# Overhangs

Overhangs are areas of a print that extend outward without full support underneath.  
Low overhang angles can be printed without support, while higher angles may require support, speed reduction, or specific settings to ensure good print quality.

- [Detect overhang wall](#detect-overhang-wall)
- [Unsupported wall last](#unsupported-wall-last)
- [Make overhang printable](#make-overhang-printable)
    - [Maximum angle](#maximum-angle)
    - [Hole area](#hole-area)
- [Teardrop holes](#teardrop-holes)
    - [Teardrop maximum angle](#teardrop-maximum-angle)
    - [Teardrop maximum hole diameter](#teardrop-maximum-hole-diameter)
    - [Teardrop minimum top thickness](#teardrop-minimum-top-thickness)
    - [Teardrop flat tops](#teardrop-flat-tops)
    - [Teardrop grooves](#teardrop-grooves)
- [Extra perimeters on overhangs](#extra-perimeters-on-overhangs)
- [Reverse on even](#reverse-on-even)
    - [Reverse internal only](#reverse-internal-only)
    - [Reverse threshold](#reverse-threshold)

## Detect overhang wall

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `detect_overhang_wall`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--detect-overhang-wall=1`.  
Detects the overhang percentage relative to the line width and uses a different speed to print.
Walls with 100% overhang are printed with the bridge settings.

![overhang](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/overhangs/overhang.png?raw=true)

## Unsupported wall last

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `unsupported_wall_last`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--unsupported-wall-last=1`.  

Wall loops that lie entirely in mid-air, with nothing under them on the layer below, are printed once something can hold them: they are extruded after the walls that anchor them, innermost first, whatever the [walls printing order](quality_settings_wall_and_surfaces#walls-printing-order) is.

Anchorage spreads outwards, so a loop leaning on a loop that is itself anchored counts as anchored too. What is left over falls into two cases:

- A loop running alongside a supported wall belongs to the same wall stack and keeps its place before the infill, which needs it as an anchor.
- A loop that touches nothing has only the infill to rest on, so it is held back and extruded in a second wall pass after the infill of its layer. This includes loops that only the bridges of the layer can anchor, which wait until those bridges are down.

This works with both the classic and Arachne wall generators, and with either setting of [print infill first](quality_settings_wall_and_surfaces#print-infill-first).

> [!NOTE]
> Only available when [Detect overhang wall](#detect-overhang-wall) is enabled. If that condition is not met, this setting will be hidden.

## Make overhang printable

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `make_overhang_printable`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--make-overhang-printable=1`.  
This setting will modify the geometry to print overhangs without support material.  
Every overhang exceeding the [maximum angle](#maximum-angle) will be modified to be printable.

### Maximum angle

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `make_overhang_printable_angle`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--make-overhang-printable-angle=1`.  
Maximum angle of overhangs to allow after making steeper overhangs printable.  
90° will not change the model at all and allow any overhang, while 0 will replace all overhangs with conical material.

![overhang-printable](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/overhangs/overhang-printable.png?raw=true)

> [!TIP]
> Usually, a value between 45° and 60° works well for most printers and models.

### Hole area

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `make_overhang_printable_hole_size`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--make-overhang-printable-hole-size=1`.  
Maximum area of a hole in the base of the model before it's filled by conical material.  
A value of 0 will fill all the holes in the model base.

## Teardrop holes

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `teardrop_holes`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--teardrop-holes=1`.  
Removes material above holes that run sideways through the part, so their top becomes a pointed roof (a teardrop) that prints without support.
Unlike [Make overhang printable](#make-overhang-printable), which adds material inside the hole, the hole itself is kept, so it does not need to be drilled out after printing.

Round holes and other straight holes (an oval, a D, a slot with round ends) are found in the model, also those cut by negative volumes, whatever the source (STL, STEP, Design tab). The option can be switched on per object or inside a modifier. Only the part of a hole's top that overhangs more than the [maximum angle](#teardrop-maximum-angle) is changed.

Tilted holes get the smaller roof they need; a hole tilted by 90° minus the angle or more already prints without one and is left alone. The roof runs along the hole up to the faces it leaves through, through holes that cross it, and up to a window or recess it opens into; the space outside the part is never cut into.

Not changed: vertical holes and their counterbores (see [Make overhang printable](#make-overhang-printable)), holes wider than the [maximum hole diameter](#teardrop-maximum-hole-diameter), spherical cavities, and shallow dimples such as engraved lettering on a side face.

### Teardrop maximum angle

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `teardrop_holes_angle`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--teardrop-holes-angle=45`.  
Overhang angle, measured from vertical, that the roof of a hole may have. The roof flanks are built at this angle.
45° gives the classic teardrop with a 90° tip; the tip sits `r / sin(angle)` above the hole centre.

> [!TIP]
> Printers with strong part cooling print PLA well at 55–60°; keep 45° for weak cooling, PETG or ABS.

### Teardrop maximum hole diameter

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `teardrop_holes_max_diameter`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--teardrop-holes-max-diameter=10`.  
Only holes up to this width across their axis are changed. Larger openings are left to bridges or support.

### Teardrop minimum top thickness

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `teardrop_holes_min_top_thickness`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--teardrop-holes-min-top-thickness=1`.  
Material kept between the roof of a hole and a top surface, a step or another hole near it, in every direction.
Where the full tip does not fit, the roof is cut flat across its whole width.

### Teardrop flat tops

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `teardrop_holes_flat_tops`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--teardrop-holes-flat-tops=1`.  
Include flat tops: also give a pointed roof to holes with a flat top, such as rectangular slots or the openings between pillars under a flange.
When off, only holes with a curved or sloped top are changed.

### Teardrop grooves

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `teardrop_holes_grooves`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--teardrop-holes-grooves=1`.  
Include grooves: also give a pointed roof to grooves, holes that are open to the side along their length (a half-round groove in a side face gets half a teardrop), and to shallow dimples.
When off, only holes closed at the top are changed.

## Extra perimeters on overhangs

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `extra_perimeters_on_overhangs`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--extra-perimeters-on-overhangs=1`.  
Create additional perimeter (overhang wall) paths over steep overhangs and areas where bridges cannot be anchored.

This option only works when [Detect overhang walls](#detect-overhang-wall) is enabled, even though it stays visible and editable when that option is off.

![extra-perimeters-on-overhangs](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/overhangs/extra-perimeters-on-overhangs.png?raw=true)

## Reverse on even

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `overhang_reverse`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--overhang-reverse=1`.  
Extrude perimeters that have a part over an overhang in the reverse direction on even layers. This alternating pattern can drastically improve steep overhangs thanks to material squishing direction.

This setting can also help reduce part warping due to the reduction of stresses as they are now distributed in alternating directions. Useful for warp-prone materials, like ABS/ASA, and also for elastic filaments, like TPU and Silk PLA.  
It can also help reduce warping on floating regions over supports.

For this setting to be the most effective, it is recommended to set the [Reverse Threshold](#reverse-threshold) to 0 so that all walls print in alternating directions on even layers irrespective of their overhang degree.
A disadvantage of this setting is that the outer wall may show a texture due to the alternating extrusion direction.

![reverse-odd-texture](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/Precision/reverse-odd-texture.png?raw=true)

### Reverse internal only

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `overhang_reverse_internal_only`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--overhang-reverse-internal-only=1`.  
A simple way to reduce the texture on the outer wall is to only reverse the internal walls.
This will still provide almost all of the benefits of alternating extrusion direction on even layers (if using [inner/outer](quality_settings_wall_and_surfaces#innerouter)), but the outer wall will be printed in the same direction, resulting in a smoother surface finish.

### Reverse threshold

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `overhang_reverse_threshold`.  
[Type](option_type#integer-float-percentage): `Float or Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--overhang-reverse-threshold=20%`.  
You can set a threshold for the overhang reversal to be considered useful.
Can be set as:

- **0**: Disables the threshold, meaning that all walls will be reversed on even layers.
- **mm**: A fixed distance in millimeters.
- **%**: A percentage of the perimeter width.

When using this setting, the walls will make the reversal texture in the layers where the overhang is above the threshold, and the rest of the walls will be printed in the normal direction.
This could result in uneven texture, sometimes considered worse than the full reversal texture, so it is recommended to use this setting only if you are sure that the overhang reversal will not be useful for your model.

> [!NOTE]
> Only available when:
>
> - [Detect overhang wall](#detect-overhang-wall) is enabled
> - [Reverse on even](#reverse-on-even) is enabled
> - [Reverse internal only](#reverse-internal-only) is disabled
>
> If those conditions are not met, this setting will be hidden.
