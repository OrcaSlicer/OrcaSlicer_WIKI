# Infill

Infill is the internal structure of a 3D print, providing strength and support. It can be adjusted to balance material usage, print time, and part strength.

- [Sparse infill density](#sparse-infill-density)
- [Fill Multiline](#fill-multiline)
    - [Use cases](#use-cases)
    - [Print time](#print-time)
    - [Strategy](#strategy)
        - [Classic Strategy](#classic-strategy)
        - [Crossing Strategy](#crossing-strategy)
        - [Non-Crossing Strategy](#non-crossing-strategy)
- [Direction and Rotation](#direction-and-rotation)
    - [Direction](#direction)
    - [Rotation](#rotation)
    - [Symmetric infill Y axis](#symmetric-infill-y-axis)
- [Infill Wall Overlap](#infill-wall-overlap)
- [Apply gap fill](#apply-gap-fill)
- [Filter out tiny gaps](#filter-out-tiny-gaps)
- [Anchor](#anchor)
- [Internal Solid Infill](#internal-solid-infill)
- [Extra Solid Infill](#extra-solid-infill)
    - [Interval Pattern](#interval-pattern)
    - [Explicit Layer List](#explicit-layer-list)
- [Sparse Infill Pattern](#sparse-infill-pattern)
- [Sparse Infill Smooth Factor](#sparse-infill-smooth-factor)
    - [How rounded corners are printed](#how-rounded-corners-are-printed)
    - [Print time and material](#print-time-and-material)
    - [Best smooth factor for speed](#best-smooth-factor-for-speed)
    - [Supported patterns](#supported-patterns)
    - [Corners left sharp](#corners-left-sharp)
- [Top-Bottom Direction](#top-bottom-direction)
- [Separated Infills](#separated-infills)
- [Credits](#credits)

## Sparse infill density

[Mode](option_mode): `Simple`.  
[Variable](built_in_placeholders_variables): `sparse_infill_density`.  
[Type](option_type#integer-float-percentage): `Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--sparse-infill-density=20%`.  
Infill density determines the amount of material used to fill the interior of a 3D print. It is usually expressed as a percentage, with 100% being completely solid.

- Higher density increases
    - Strength
    - Material usage
    - Print time.

> [!NOTE]
> Density is usually calculated as a percentage of the total infill volume, not the total print volume.  
> Nevertheless, **not all patterns interpret density the same way**, so the actual material usage may vary.  
> You can see each pattern's material usage in the [Patterns section](strength_settings_patterns).

## Fill Multiline

[Mode](option_mode): `Simple`.  
[Variable](built_in_placeholders_variables): `fill_multiline`.  
[Type](option_type#integer-float-percentage): `Integer`.  
[CLI Example](cli_mode#setting-overrides): `--fill-multiline=1`.  
This setting allows the selected [infill pattern](#sparse-infill-pattern) to be generated using up to 10 parallel extrusion lines per path, while preserving both the defined [infill density](#sparse-infill-density) and the overall material usage.

To check which patterns support multiline infill, see the Patterns Quick Reference table in the [Infill Patterns Wiki List](strength_settings_patterns_quick_reference) or each pattern's specifics in the [Patterns section](strength_settings_patterns).

![multiline-infill](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/multiline-infill.png?raw=true)

> [!NOTE]
> Orca's approach is different from other slicers that simply multiply the number of lines and material usage, generating a denser infill than expected.  
> Orca Slicer keeps the cross-section constant for the set density.
>
>| Infill   Density % | Infill Lines | Orca Density | Other Slicers Density |
>|--------------------|--------------|--------------|-----------------------|
>| 10%                | 2            | 10%          | 20%                   |
>| 25%                | 2            | 25%          | 50%                   |
>| 40%                | 2            | 40%          | 80%                   |
>| 10%                | 3            | 10%          | 30%                   |
>| 25%                | 3            | 25%          | 75%                   |
>| 40%                | 3            | 40%          | 100%                  |
>| 10%                | 5            | 10%          | 50%                   |
>| 25%                | 5            | 25%          | 100%                  |
>| 40%                | 5            | 40%          | 100%                  |

### Use cases

- Increasing the number of lines (e.g., 2 or 3) can **improve part strength** and **print speed** without increasing material usage.
- **Fire-retardant applications:** Some flame-resistant materials (like PolyMax PC-FR) require a minimum printed wall/infill thickness—often 1.5–3 mm—to comply with standards. Since infill contributes to overall part thickness, using multiple lines helps achieve the necessary thickness without switching to a large nozzle or printing with 100% infill. This is especially useful for high-temperature materials like PC, which are prone to warping when fully solid.
- Creating **aesthetic** infill patterns (like [Grid](strength_settings_patterns#grid) or [Honeycomb](strength_settings_patterns#honeycomb)) with multiple line widths—without relying on CAD modeling or being limited to a single extrusion width.
- Increasing stability for weak infill patterns like [Lightning](strength_settings_patterns#lightning).  
- Printing gears and other mechanisms, because multiline infill transfers torque better.  

![infill-multiline-aesthetic](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/infill-multiline-aesthetic.gif?raw=true)

### Print time

With more lines, the pattern is laid out that many times larger and each of its lines is printed as that many parallel lines, so the same density prints the same length of line. That length has fewer corners and gentler curves, where the nozzle has to slow down, and the lines of a group end next to each other, where they are joined instead of traveling between them.

In the [infill analysis](strength_settings_patterns#multiline), more lines usually printed faster:

- Curved and angular patterns gain the most: [Gyroid](strength_settings_patterns#gyroid), [TPMS-D](strength_settings_patterns#tpms-d), [TPMS-FK](strength_settings_patterns#tpms-fk), [Honeycomb](strength_settings_patterns#honeycomb), [3D Honeycomb](strength_settings_patterns#3d-honeycomb) and [Hilbert Curve](strength_settings_patterns#hilbert-curve) printed 15-21% faster with 2 lines and 23-32% faster with 3.
- The other patterns whose lines do not cross printed 3-26% faster.
- Patterns whose lines cross take longer: the [Non-Crossing](#non-crossing-strategy) paths of [Grid](strength_settings_patterns#grid), [Triangles](strength_settings_patterns#triangles), [Tri-hexagon](strength_settings_patterns#tri-hexagon), [Cubic](strength_settings_patterns#cubic), [Quarter Cubic](strength_settings_patterns#quarter-cubic), [Adaptive Cubic](strength_settings_patterns#adaptive-cubic) and [Support Cubic](strength_settings_patterns#support-cubic) turn at every crossing instead of running straight across. They took 21-87% longer than with 1 line, and [Concentric](strength_settings_patterns#concentric) 16-22% longer.
- With the [Crossing](#crossing-strategy) strategy, those patterns keep their straight lines: [Grid](strength_settings_patterns#grid), [Triangles](strength_settings_patterns#triangles), [Tri-hexagon](strength_settings_patterns#tri-hexagon), [Cubic](strength_settings_patterns#cubic) and [Quarter Cubic](strength_settings_patterns#quarter-cubic) printed 2 and 3 lines within 2% of the time of 1 line, [Adaptive Cubic](strength_settings_patterns#adaptive-cubic) and [Support Cubic](strength_settings_patterns#support-cubic) 7-35% slower.

Each pattern's 2 and 3 lines entries in the [Patterns section](strength_settings_patterns) show its own print time over a single line.

> [!TIP]
> Three other settings cut the time of the sparse infill, with or without multiline:
>
> - [Reduce Infill Retraction](others_settings_g_code_output#reduce-infill-retraction) skips the retraction, wipe and Z-hop of travels that stay inside the infill, where oozing can't be seen. Each skipped retraction saves tens of milliseconds, which add up over the thousands of infill travels of a large print.
> - [Infill Combination](strength_settings_advanced#infill-combination) prints the sparse infill of several layers as one thicker layer, while the walls keep the original layer height. Fewer, thicker layers mean fewer infill moves for the same volume.
> - [Sparse Infill Smooth Factor](#sparse-infill-smooth-factor) rounds the corners of the sparse infill path, so the toolhead keeps more of its speed through the turns. At `100%` it shortened the infill print time of the patterns that support it by 4-25% (see [how much for each pattern](#print-time-and-material)), at the cost of a larger G-code file, which [grows with a finer resolution](#how-rounded-corners-are-printed).

### Strategy

[Mode](option_mode): `Expert`.  
[Variable](built_in_placeholders_variables): `sparse_infill_strategy`.  
[Type](option_type#choice): `Choice`.  
[Options](option_type#choice): `default, crossing, non_crossing`.  
[CLI Example](cli_mode#setting-overrides): `--sparse-infill-strategy=default`.  

> [!IMPORTANT]
> NEW FEATURE: **Sparse infill strategy**  
> Available in: [Nightly builds](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/nightly-builds).

The way multiple lines are generated depends on the selected infill pattern.  
The lines of [Grid](strength_settings_patterns#grid), [Triangles](strength_settings_patterns#triangles), [Tri-hexagon](strength_settings_patterns#tri-hexagon), [Cubic](strength_settings_patterns#cubic), [Quarter Cubic](strength_settings_patterns#quarter-cubic), [Adaptive Cubic](strength_settings_patterns#adaptive-cubic) and [Support Cubic](strength_settings_patterns#support-cubic) cross each other, and this setting chooses what they do where they meet. It is hidden for the other patterns, which lay out their lines in only one way.

- **Default:** [Crossing](#crossing-strategy) with a single line, [Non-Crossing](#non-crossing-strategy) with more than one line.
- **Crossing:** the lines run straight across each other, also with more than one line (see [Crossing Strategy](#crossing-strategy)). The lines of two walls overlap at every crossing, which over-extrudes there.
- **Non-Crossing:** the lines turn back where they meet instead of crossing, also with a single line, so the walls touch without overlapping (see [Non-Crossing Strategy](#non-crossing-strategy)).

Each strategy has its own advantages:

- **Non-Crossing with a single line** lets the [Sparse Infill Smooth Factor](#sparse-infill-smooth-factor) round [Grid](strength_settings_patterns#grid), [Triangles](strength_settings_patterns#triangles), [Tri-hexagon](strength_settings_patterns#tri-hexagon), [Cubic](strength_settings_patterns#cubic) and [Quarter Cubic](strength_settings_patterns#quarter-cubic), whose straight crossing lines have no corner to round. On [Tri-hexagon](strength_settings_patterns#tri-hexagon), the rounded paths make a pattern of circles.
  The paths turn at every crossing, so they print slower than crossing lines: in the [infill analysis](strength_settings_patterns#multiline) they took 2 to 2.3 times as long without smoothing. With the smooth factor at `100%` they took 6-18% less time, still 1.4 to 2 times as long as crossing lines (see [Print time and material](#print-time-and-material)). Their many short moves also make the infill G-code 5 to 14 times as large.
- **Crossing with more than one line** keeps every wall straight and continuous across the crossings, which prints faster and makes a stronger infill. In the [infill analysis](strength_settings_patterns#multiline), [Grid](strength_settings_patterns#grid), [Triangles](strength_settings_patterns#triangles), [Tri-hexagon](strength_settings_patterns#tri-hexagon), [Cubic](strength_settings_patterns#cubic) and [Quarter Cubic](strength_settings_patterns#quarter-cubic) printed 2 and 3 lines in about the same time as a single line, 19-45% less time than with Non-Crossing, and [Adaptive Cubic](strength_settings_patterns#adaptive-cubic) and [Support Cubic](strength_settings_patterns#support-cubic) in 21-28% less time than with Non-Crossing. Their infill G-code is a third to half the size, and the overlaps at the crossings take 1-6% more material.

#### Classic Strategy

For most self-intersecting infills (e.g. [Gyroid](strength_settings_patterns#gyroid)) multiline will generate closed loops to avoid overlapping lines. This may lead to some increased print time.  

In this example of a pattern of crossing lines and the [Gyroid](strength_settings_patterns#gyroid) pattern, you can see (in purple) the closed loops generated to avoid overlapping lines.

![infill-multiline-closed-loops](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/infill-multiline-closed-loops.png?raw=true)

#### Crossing Strategy

With the Crossing [Strategy](#strategy), [Grid](strength_settings_patterns#grid), [Triangles](strength_settings_patterns#triangles), [Tri-hexagon](strength_settings_patterns#tri-hexagon), [Cubic](strength_settings_patterns#cubic), [Quarter Cubic](strength_settings_patterns#quarter-cubic), [Adaptive Cubic](strength_settings_patterns#adaptive-cubic) and [Support Cubic](strength_settings_patterns#support-cubic) keep the straight lines of their single-line pattern. With more than one line, each wall is printed as that many parallel copies of its line, a line width apart, running straight across the other walls.  
The lines of two walls overlap at every crossing, so the crossings are over-extruded.

> [!WARNING]
> With more than 3 lines, the walls overlap over a large area at every crossing, which can over-extrude there and make the nozzle scrape the infill. OrcaSlicer warns about it when it slices. Use the [Non-Crossing](#non-crossing-strategy) strategy or fewer lines.

#### Non-Crossing Strategy

[Grid](strength_settings_patterns#grid), [Triangles](strength_settings_patterns#triangles), [Tri-hexagon](strength_settings_patterns#tri-hexagon), [Cubic](strength_settings_patterns#cubic), [Quarter Cubic](strength_settings_patterns#quarter-cubic), [Adaptive Cubic](strength_settings_patterns#adaptive-cubic) & [Support Cubic](strength_settings_patterns#support-cubic) patterns use a Non-crossing multiline strategy by default, or with any number of lines when [Strategy](#strategy) is set to Non-Crossing.
For these infill patterns, an alternative approach is used, generating trapezoidal trajectories designed to avoid self-intersections of the infill lines. In each layer, the pattern rotates to ensure isotropic strength.  
This strategy improves printing times by avoiding closed loops in favor of continuous printing paths.  
With a single line, each path is printed as it is: one line that turns back at every crossing, a line width from the line it meets.  
[3D Honeycomb](strength_settings_patterns#3d-honeycomb) is also non-crossing: it draws its multiline copies itself as parallel waves that never cross.  

> [!IMPORTANT]
> NEW FEATURE: **Non-Crossing Quarter Cubic**  
> Available in: [Nightly builds](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/nightly-builds).

- [Cubic](strength_settings_patterns#cubic) paths follow the same lines as its single-line pattern, so they still shift with the layer height: most layers look like [Tri-hexagon](strength_settings_patterns#tri-hexagon), and the layers where the three line directions meet look like [Triangles](strength_settings_patterns#triangles).
- [Quarter Cubic](strength_settings_patterns#quarter-cubic) paths also follow the same lines as its single-line pattern. Parallel lines still come together until their walls touch, and where they are too close for a path to turn, it runs straight from one to the other.
- [Adaptive Cubic](strength_settings_patterns#adaptive-cubic) and [Support Cubic](strength_settings_patterns#support-cubic) paths follow their lines of every cube size. Where a finer line ends on a coarser one, its path stops against the path of the coarser line.

![infill-multiline-non-crossing](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/infill-multiline-non-crossing.gif?raw=true)

## Direction and Rotation

These settings control the orientation of the sparse and solid infill lines to optimize strength and material usage.

### Direction

[Mode](option_mode): `Advanced`.  
[Variables](built_in_placeholders_variables): `infill_direction`, `solid_infill_direction`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--infill-direction=1` (same pattern for the other variables above).  
Controls the direction of the infill lines to optimize or strengthen the print.

[Adaptive Cubic](strength_settings_patterns#adaptive-cubic) and [Support Cubic](strength_settings_patterns#support-cubic) do not support rotation, so the sparse infill direction and the sparse infill [rotation template](#rotation) are disabled for them. The solid infill direction and rotation template are not affected.

![fill-direction](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/fill-direction.png?raw=true)

> [!TIP]
> Enable [Align directions to model](strength_settings_advanced#align-directions-to-model) to make this direction follow the model's orientation on the build plate.

### Rotation

This parameter sets the sparse (or solid) infill direction for each layer according to the specified template. When a template is set, the matching [Direction](#direction) setting is ignored.  
The template is a comma-separated list of angles in degrees.

For example:

```c++
0,90
```

![fill-rotation](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/fill-rotation.png?raw=true)

The first layer uses 0°, the second uses 90°, and the pattern repeats for subsequent layers.

Other examples:

```c++
0,45,90
```

```c++
0,60,120,180
```

> [!NOTE]
> If there are more layers than angles, the sequence repeats.

> [!TIP]
> You can use [Template Metalanguage for infill rotation](strength_settings_infill_rotation_template_metalanguage) to create more complex patterns, which can also move the infill and change its density.

> [!IMPORTANT]
> Not all sparse [patterns](strength_settings_patterns) support rotation.

### Symmetric infill Y axis

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `symmetric_infill_y_axis`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--symmetric-infill-y-axis=1`.  
When enabled, the infill pattern is mirrored about an axis parallel to the Y axis that passes through the center of the object. This can help achieve more uniform strength distribution in certain geometries.

> [!IMPORTANT]
> This setting is only available for the [Zig Zag](strength_settings_patterns#zig-zag), [Cross Zag](strength_settings_patterns#cross-zag) and [Locked Zag](strength_settings_patterns#locked-zag) patterns.

You can apply this setting with multiple objects or using modifiers to control infill orientation for different parts of your print.  
For example, you might want to mirror the infill pattern of symmetric components, like airplane wings or boat hulls, to enhance their structural integrity without needing a 45° rotation.

![symmetric_infill_y_axis](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/symmetric_infill_y_axis.png?raw=true)

## Infill Wall Overlap

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `infill_wall_overlap`.  
[Type](option_type#integer-float-percentage): `Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--infill-wall-overlap=20%`.  
Infill area is enlarged slightly to overlap with wall for better bonding. The percentage value is approximately relative to the inner wall line width. More precisely, it is relative to half the inner wall line spacing plus half the internal solid infill line spacing with the [Classic](quality_settings_wall_generator#classic) wall generator, and to the inner wall line spacing with [Arachne](quality_settings_wall_generator#arachne) and [Argentum](quality_settings_wall_generator#argentum) (the outer wall line spacing in both cases where only one wall is printed). Set this value to ~10-15% to minimize potential over-extrusion and accumulation of material resulting in rough surfaces.

- **Infill Wall Overlap Off**

![InfillWallOverlapOff](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/InfillWallOverlapOff.svg?raw=true)

- **Infill Wall Overlap On**

![InfillWallOverlapOn](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/InfillWallOverlapOn.svg?raw=true)

## Apply gap fill

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `gap_fill_target`.  
[Type](option_type#choice): `Choice`.  
[Options](option_type#choice): `everywhere, topbottom, nowhere`.  
[CLI Example](cli_mode#setting-overrides): `--gap-fill-target=everywhere`.  
Enables gap fill for the selected solid surfaces.  
The minimum gap length that will be filled can be controlled with the [Filter out tiny gaps](#filter-out-tiny-gaps) option.

1. **Everywhere:** Applies gap fill to top, bottom and internal solid surfaces for maximum strength.
2. **Top and bottom surfaces:** Applies gap fill to top and bottom surfaces only, balancing print speed, reducing potential over-extrusion in the solid infill and making sure the top and bottom surfaces have no pinhole gaps.
3. **Nowhere:** Disables gap fill for all solid infill areas.

Note that if using the [Classic](quality_settings_wall_generator#classic) or [Argentum](quality_settings_wall_generator#argentum) wall generator, gap fill may also be generated between perimeters, if a full width line cannot fit between them.
That perimeter gap fill is not controlled by this setting.

If you would like all gap fill, including the one between perimeters, removed, set the Filter out tiny gaps value to a large number, like 999999.

However, this is not advised, as gap fill between perimeters contributes to the model's strength. For models where excessive gap fill is generated between perimeters, a better option would be to switch to the [Arachne](quality_settings_wall_generator#arachne) or [Argentum](quality_settings_wall_generator#argentum) wall generator and use this option to control whether the cosmetic top and bottom surface gap fill is generated.

## Filter out tiny gaps

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `filter_out_gap_fill`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--filter-out-gap-fill=1`.  
Don't print gap fill with a length smaller than the specified threshold (in mm).  
This setting applies to top, bottom and solid infill and, if using the [Classic](quality_settings_wall_generator#classic) or [Argentum](quality_settings_wall_generator#argentum) wall generator, to wall gap fill.

## Anchor

[Mode](option_mode): `Advanced`.  
[Variables](built_in_placeholders_variables): `infill_anchor_max`, `infill_anchor`.  
[Type](option_type#integer-float-percentage): `Float or Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--infill-anchor-max=20%` (same pattern for the other variables above).  
Connect an infill line to an internal perimeter with a short segment of an additional perimeter. If expressed as a percentage (example: 15%), it is calculated over the infill extrusion width.
OrcaSlicer tries to connect two close infill lines to a short perimeter segment. If no such perimeter segment shorter than the Maximum length of the infill anchor is found, the infill line is connected to a perimeter segment at just one side and the length of the perimeter segment taken is limited to the Sparse infill anchor length, but no longer than the Maximum length of the infill anchor. If the Maximum length of the infill anchor is set to 0, the old algorithm for infill connection is used, which should create the same result as 1000 & 0.

When a line end cannot be connected to its neighbor, its anchor runs along the wall toward the nearest free line end, where the next infill path usually starts. Two line ends whose anchors would meet are connected instead. With [multiline](#fill-multiline) infill, an anchor stops short of the other lines of its group instead of printing over them.

Line ends left next to each other, about two line widths apart or closer, are joined with a short straight segment so they print as one path, also when the Maximum length of the infill anchor is `0`.

[Concentric](strength_settings_patterns#concentric) loops follow the outline of the infill area instead of ending at the walls, so there is nothing to anchor and both settings are hidden for that pattern.  
With the [Line](strength_settings_patterns#line) pattern both settings are disabled, and the Sparse infill anchor length is also disabled whenever the Maximum length of the infill anchor is `0`.

- **Anchor Off**

![InfillAnchorOff](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/InfillAnchorOff.png?raw=true)

- **Anchor On**

![InfillAnchorOn](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/InfillAnchorOn.png?raw=true)

## Internal Solid Infill

[Mode](option_mode): `Simple`.  
[Variable](built_in_placeholders_variables): `internal_solid_infill_pattern`.  
[Type](option_type#choice): `Choice`.  
[Options](option_type#choice): `monotonic, monotonicline, rectilinear, alignedrectilinear, concentric, contourconcentric, spiralinset, hilbertcurve, archimedeanchords, octagramspiral`.  
[CLI Example](cli_mode#setting-overrides): `--internal-solid-infill-pattern=monotonic`.  
Line pattern of internal solid infill. If [Detect narrow internal solid infill](strength_settings_advanced#detect-narrow-internal-solid-infill) is enabled, the [Concentric pattern](strength_settings_patterns#concentric) will be used for small areas.

## Extra Solid Infill

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `extra_solid_infills`.  
[Type](option_type#text): `Text`.  
[CLI Example](cli_mode#setting-overrides): `--extra-solid-infills=value`.  
Insert extra solid infills at specific layers to add strength at critical points in your print. This feature allows you to strategically reinforce your part without changing the overall sparse infill density.

![extra-solid-infill](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/extra-solid-infill.gif?raw=true)

The pattern supports two formats:

### Interval Pattern

- **Simple interval**: `N` - Insert 1 solid layer every N layers, equal to `N#1`
- **Multiple layers**: `N#K` - Insert K consecutive solid layers every N layers
- **Optional K**: `N#` - Shorthand for `N#1`

Examples:

```text
5 or 5#1    # Insert 1 solid layer every 5 layers
5#          # Same as 5#1
10#2        # Insert 2 consecutive solid layers every 10 layers
```

### Explicit Layer List

Specify exact layer numbers (1-based) using comma-separated values. Each entry may be a single layer `N` or a range `N#K` to insert K consecutive solid layers starting at layer N:

```text
1,7,9       # Insert solid layers at layers 1, 7, and 9
5,15,25     # Insert solid layers at layers 5, 15, and 25
5,9#2,18    # Insert at 5; at 9 and 10 (because #2); and at 18
```

> [!NOTE]
>
> - Layer numbers are 1-based (first layer is layer 1)
> - `#K` is optional in both interval and explicit list entries (`N#` equals `N#1`)
> - Solid infill replaces the sparse infill only on the selected layers; all other layers keep the normal sparse infill pattern

> [!TIP]
> Use this feature to:
>
> - Add strength at stress concentration points
> - Reinforce mounting holes or attachment points
> - Create internal structure for functional parts
> - Add periodic reinforcement for tall prints
> - Insert a single solid layer at a specific height by using an explicit list with a leading 0, which will be ignored because layer indices are 1-based. Example: `0,15` inserts a solid layer only at layer 15.

> [!WARNING]
> Layers that include solid infill can take significantly longer than surrounding layers. This time differential may lead to z-banding-like bulges. Consider adjusting cooling or speeds if you observe artifacts.

## Sparse Infill Pattern

[Mode](option_mode): `Simple`.  
[Variable](built_in_placeholders_variables): `sparse_infill_pattern`.  
[Type](option_type#choice): `Choice`.  
[Options](option_type#choice): `rectilinear, alignedrectilinear, zigzag, crosszag, lockedzag, line, grid, triangles, tri-hexagon, cubic, adaptivecubic, quartercubic, supportcubic, lightning, honeycomb, 3dhoneycomb, lateral-honeycomb, lateral-lattice, crosshatch, tpmsd, tpmsfk, gyroid, concentric, hilbertcurve, archimedeanchords, octagramspiral`.  
[CLI Example](cli_mode#setting-overrides): `--sparse-infill-pattern=rectilinear`.  
> [!TIP]
> See [Infill Patterns Wiki List](strength_settings_patterns) with **detailed specifications**, including their strengths and weaknesses.

## Sparse Infill Smooth Factor

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `sparse_infill_smooth_factor`.  
[Type](option_type#integer-float-percentage): `Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--sparse-infill-smooth-factor=20%`.  

Rounds the corners of the sparse infill path, replacing each sharp direction change with a curve that joins the two straight legs meeting at it. The curvature of the curve grows from zero at both legs, so the nozzle eases into and out of the turn instead of snapping into it.  
`0%` keeps the original sharp path, while `100%` produces the largest possible curves between adjacent infill lines. A curve never consumes more than half of the shorter leg on each side of a corner, so the curves of two neighboring corners meet at most at the midpoint of the segment they share and never overlap.

Smoothing the corners reduces plastic shrinkage at each turn and helps keep the nozzle from scratching the infill during travel moves made with little or no Z-hop. It also lets the toolhead keep more of its speed through the turns instead of decelerating into every corner.

Example with the [Octagram Spiral](strength_settings_patterns#octagram-spiral) pattern:

- **0%:** the original sharp path.

![infill-smooth-factor-0](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/infill-smooth-factor-0.png?raw=true)

- **50%:** each curve reaches a quarter of the shorter leg on both sides of the corner.

![infill-smooth-factor-50](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/infill-smooth-factor-50.png?raw=true)

- **100%:** the curves of two neighboring corners meet at the midpoint of the segment they share, leaving no straight section between them.

![infill-smooth-factor-100](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/infill-smooth-factor-100.png?raw=true)

### How rounded corners are printed

A curve is printed as straight moves, and the printer slows down at each junction between two moves by how much it turns there. A rounded corner is therefore printed as the polygon of the curve's tangents taken at equal steps of direction, so every one of its vertices turns by the same angle.

How many vertices a corner gets follows the [G-code resolution](quality_settings_precision#resolution), like every other path: the fewest that keep the polygon within the resolution of the curve. It depends only on the shape of the corner and the resolution, not on the printer, and a larger curve takes more vertices.

Corners are never split more finely than at a resolution of 0.005 mm, even when the resolution is finer. G-code coordinates are rounded to 0.001 mm, which makes the turns of a more finely split corner uneven, so it prints no faster. Its moves also come so close together that the printer may not process them as fast as it prints them: at a resolution of 0.001 mm and 10,000 mm/s², a Klipper printer has to plan about 1,100 moves per second through the curves, and when it falls behind it stops in the middle of the infill, pauses that the preview does not show.

The vertices are what make a rounded corner fast: each one is a slowdown, and the gentler its turn, the less it slows the toolhead. A curve split into a few vertices saves little, and can even print slower than the sharp corner, as the short moves between its vertices leave no room to accelerate.

A curve is only as fast as its sharpest vertex. On a Klipper printer with a square corner velocity of 9 mm/s and 10,000 mm/s² acceleration, a vertex turning by 13.6 degrees allows about 69 mm/s, and one turning by 9 degrees about 104 mm/s. At `100%` the curves of neighboring corners meet on patterns like [Hilbert Curve](strength_settings_patterns#hilbert-curve), so the whole infill path is curves and runs at that speed rather than at the sparse infill speed. That is why the [G-code resolution](quality_settings_precision#resolution), which sets how finely a curve is split, matters most on those patterns.

### Print time and material

Rounded corners let the toolhead keep more of its speed through the turns, so the infill prints faster. This is how much shorter the print time of the sparse infill was than with `0%`, counting the travel between its lines, in the setup of the [infill analysis](strength_settings_patterns_quick_reference) (the mean of a 100 mm cube, a 3DBenchy and the Stanford bunny at 5, 15, 30 and 50% density, on a Klipper printer). The rows with lines use the [Non-Crossing](#non-crossing-strategy) [Strategy](#strategy), the only one with corners to round:

| Pattern | 25% | 50% | 75% | 100% |
| :-- | --: | --: | --: | --: |
| [Octagram Spiral](strength_settings_patterns#octagram-spiral) | 9% | 17% | 23% | 29% |
| [3D Honeycomb](strength_settings_patterns#3d-honeycomb) | 3% | 10% | 14% | 21% |
| [Honeycomb](strength_settings_patterns#honeycomb) | 2% | 9% | 13% | 19% |
| [Hilbert Curve](strength_settings_patterns#hilbert-curve) | 1% | 5% | 9% | 18% |
| [Tri-hexagon](strength_settings_patterns#tri-hexagon), 1 line Non-Crossing | 0% | 8% | 10% | 18% |
| [Tri-hexagon](strength_settings_patterns#tri-hexagon), 3 lines | 4% | 8% | 12% | 16% |
| [Tri-hexagon](strength_settings_patterns#tri-hexagon), 2 lines | 6% | 11% | 11% | 16% |
| [Cubic](strength_settings_patterns#cubic), 3 lines | 3% | 6% | 10% | 13% |
| [Cubic](strength_settings_patterns#cubic), 2 lines | 4% | 8% | 9% | 13% |
| [Cubic](strength_settings_patterns#cubic), 1 line Non-Crossing | 0% | 5% | 8% | 13% |
| [Cross Hatch](strength_settings_patterns#cross-hatch) | 2% | 5% | 8% | 12% |
| [Grid](strength_settings_patterns#grid), 3 lines | 1% | 5% | 5% | 10% |
| [Quarter Cubic](strength_settings_patterns#quarter-cubic), 3 lines | 1% | 5% | 7% | 10% |
| [Quarter Cubic](strength_settings_patterns#quarter-cubic), 2 lines | 2% | 5% | 8% | 9% |
| [Grid](strength_settings_patterns#grid), 2 lines | 2% | 3% | 9% | 8% |
| [Quarter Cubic](strength_settings_patterns#quarter-cubic), 1 line Non-Crossing | 0% | 6% | 6% | 8% |
| [Grid](strength_settings_patterns#grid), 1 line Non-Crossing | 0% | 8% | 7% | 6% |
| [Triangles](strength_settings_patterns#triangles), 1 line Non-Crossing | 0% | 2% | 1% | 6% |
| [Triangles](strength_settings_patterns#triangles), 2 lines | 0% | 1% | 2% | 5% |
| [Concentric](strength_settings_patterns#concentric) | 1% | 2% | 3% | 4% |
| [Lightning](strength_settings_patterns#lightning) | 1% | 2% | 2% | 3% |
| [Triangles](strength_settings_patterns#triangles), 3 lines | -1% | 0% | 3% | 2% |

[Octagram Spiral](strength_settings_patterns#octagram-spiral), [Hilbert Curve](strength_settings_patterns#hilbert-curve) and [Honeycomb](strength_settings_patterns#honeycomb) cut their corners deeply enough to print 29%, 15% and 7% less material at `100%`, which is part of their time saving. The other patterns keep their material within 4%, so their saving comes from speed.

> [!NOTE]
> A rounded corner takes several moves instead of one, so the G-code file gets larger as the smooth factor goes up. At `100%` the infill G-code is about 1.5 to 3 times that of the sharp path for most patterns, about 5 times for [Honeycomb](strength_settings_patterns#honeycomb), 6 times for [Hilbert Curve](strength_settings_patterns#hilbert-curve) and 8 times for [Octagram Spiral](strength_settings_patterns#octagram-spiral), whose sharp path has very few vertices.

### Best smooth factor for speed

- **`100%` prints fastest** for almost every pattern and density in the analysis: the largest curves get the most vertices and the gentlest turns. The exceptions are close: [Grid](strength_settings_patterns#grid) with 2 lines and [Triangles](strength_settings_patterns#triangles) with 3 lines print about one point faster at `75%`, and [Grid](strength_settings_patterns#grid) with 1 Non-Crossing line two points faster at `50%`.
- **Lower factors save less.** On average `50%` saves about half of what `100%` saves, and [Triangles](strength_settings_patterns#triangles) saves almost nothing below `75%`. Use them for the look of the infill, not for speed.
- **A finer [G-code resolution](quality_settings_precision#resolution) prints faster.** It splits every corner into more and gentler turns: on the 100 mm cube at `100%`, going from 0.012 to 0.006 mm raised the mean saving from 16% to 22%, for about 1.5 times the infill G-code. Below 0.005 mm the corners [stay as they are at 0.005 mm](#how-rounded-corners-are-printed). The resolution applies to the whole print, walls included.

### Supported patterns

The setting only affects **sparse infill**, and only the [patterns](strength_settings_patterns) that implement it. It is hidden in the GUI when the selected pattern is not one of them.

- [Hilbert Curve](strength_settings_patterns#hilbert-curve)
- [Octagram Spiral](strength_settings_patterns#octagram-spiral)
- [Lightning](strength_settings_patterns#lightning)
- [Honeycomb](strength_settings_patterns#honeycomb)
- [3D Honeycomb](strength_settings_patterns#3d-honeycomb)
- [Concentric](strength_settings_patterns#concentric)
- [Cross Hatch](strength_settings_patterns#cross-hatch)
- With the [Non-Crossing](#non-crossing-strategy) [Strategy](#strategy) only, which the default uses with more than one line:
    - [Grid](strength_settings_patterns#grid)
    - [Triangles](strength_settings_patterns#triangles)
    - [Tri-hexagon](strength_settings_patterns#tri-hexagon)
    - [Cubic](strength_settings_patterns#cubic)
    - [Quarter Cubic](strength_settings_patterns#quarter-cubic)

> [!NOTE]
> [Grid](strength_settings_patterns#grid), [Triangles](strength_settings_patterns#triangles), [Tri-hexagon](strength_settings_patterns#tri-hexagon), [Cubic](strength_settings_patterns#cubic) and [Quarter Cubic](strength_settings_patterns#quarter-cubic) are only rounded in their trapezoidal, [Non-Crossing](#non-crossing-strategy) form, which the default [Strategy](#strategy) uses with more than one line per infill wall. Set the Strategy to Non-Crossing to round them with a single line too. Crossing lines are straight, with no corner to round.

### Corners left sharp

Not every vertex of a supported pattern can be rounded, so some parts of the path stay as they are:

- **Hairpins.** A turn that doubles back on itself (a direction change sharper than about 154 degrees) would collapse into a degenerate loop instead of a curve, so it is left sharp. This is what keeps the tips of the [Lightning](strength_settings_patterns#lightning) branches pointed.
- **Straight layers.** Layers where a pattern degenerates into straight lines have no corner to round — the flat layers of [3D Honeycomb](strength_settings_patterns#3d-honeycomb), the repeat layers of [Cross Hatch](strength_settings_patterns#cross-hatch) and the straight base lines of the [Triangles](strength_settings_patterns#triangles) family.
- **[Concentric](strength_settings_patterns#concentric) corners that would leave the fill region.** Its loops are offsets of the region rather than a path clipped to it, and rounding always cuts toward the inside of the turn. Around a hole, at a concave feature or across a thin region that cut falls outside the fill and would put the extrusion over a wall, so those corners keep their original shape. The reach is also capped at half the distance between two loops, since a loop is as long as the object rather than as long as one cell of a pattern.
- **[Lightning](strength_settings_patterns#lightning) turns are capped as well.** Cutting a corner moves the whole branch, so the reach is limited to half the distance between two branches — or, with [Fill Multiline](#fill-multiline), to half the printed branch width, which keeps the outlines drawn around merging branches from breaking up into separate loops.

## Top-Bottom Direction

[Mode](option_mode): `Simple`.  
[Variables](built_in_placeholders_variables): `top_layer_direction`, `bottom_layer_direction`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--top-layer-direction=1` (same pattern for the other variables above).  

Fixed angle (in degrees) for the top and bottom surface lines.  
![top-direction](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/directions/top-direction.png?raw=true)

The top angle also applies to ironing lines.  
Set to `-1` to follow the default solid infill [direction](#direction).

## Separated Infills

[Mode](option_mode): `Expert`.  
[Variable](built_in_placeholders_variables): `separated_infills`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--separated-infills=1`.  

Centers the internal infill of each part on itself, as if it were sliced on its own, instead of on the whole assembly.  
By default the entire assembly is treated as a single whole, so a centered or rotated infill pattern is referenced to one common center and rotates around it. When enabled, each part is centered on its own full 3D bounding box — producing the same pattern you would get by slicing that part on its own.

![separated-infills](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/separated-infills.png?raw=true)

Parts are grouped by their real geometry when deciding what shares a center:

- **Touching or overlapping parts** are treated as one body and share a single center.
- **Separate parts** with disjoint projections — including distinct 3D objects — each get their own center.
- **Disconnected islands within a single mesh** are centered separately.
- **Interleaved parts that never touch** (chains) each get an independent center.

Useful when an assembly groups several objects that should each keep a consistent, self-centered infill.

> [!NOTE]
> The main disadvantage is that, for complex and large slices, centering each part independently can increase slicing time.

Applies to sparse infill, internal solid infill and bridges. Top and bottom surfaces are not affected; see [Center Surface Pattern On](strength_settings_top_bottom_shells#center-surface-pattern-on) for those.  
The option is shown for the [sparse infill patterns](strength_settings_patterns) it can center:

- **Line and grid patterns:** Rectilinear, Aligned Rectilinear, Zig Zag, Cross Zag, Locked Zag, Line, Grid, Triangles, Tri-hexagon, Cubic, Quarter Cubic, Lateral Lattice, Lateral Honeycomb, Hilbert Curve, Archimedean Chords and Octagram Spiral are phased through each part's bounding-box center, and [rotated](#rotation) infill turns around it.
- **Patterns laid out from the object origin:** [Honeycomb](strength_settings_patterns#honeycomb), [3D Honeycomb](strength_settings_patterns#3d-honeycomb), [Cross Hatch](strength_settings_patterns#cross-hatch), [Gyroid](strength_settings_patterns#gyroid), [TPMS-D](strength_settings_patterns#tpms-d) and [TPMS-FK](strength_settings_patterns#tpms-fk) are moved onto each part's bounding-box center.

[Adaptive Cubic](strength_settings_patterns#adaptive-cubic) and [Support Cubic](strength_settings_patterns#support-cubic) always fill each part on its own, with cubes refined only near that part's surfaces, so the option is not shown for them.  
[Lightning](strength_settings_patterns#lightning) is generated for the whole object and is unaffected, and [Concentric](strength_settings_patterns#concentric) already follows the outline of each part.

- **Separated Infills Off:** the assembly is treated as a single whole, so the infill of every object is referenced to one common center.

![separated_infills_off](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/separated_infills_off.png?raw=true)

- **Separated Infills On:** each object in the assembly gets its own self-centered infill pattern.

![separated_infills_on](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/separated_infills_on.png?raw=true)

## Credits

- **[Fill Multiline](#fill-multiline) implementation** - [@RF47](https://github.com/RF47)
- **Wiki page:** [IanAlexis](https://github.com/IanAlexis).
