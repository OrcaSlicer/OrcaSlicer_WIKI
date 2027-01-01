# Wall Generator

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `wall_generator`.  
[Type](option_type#choice): `Choice`.  
[Options](option_type#choice): `classic, arachne, tango`.  
[CLI Example](cli_mode#setting-overrides): `--wall-generator=classic`.  
The Wall Generator defines how the outer and inner walls (perimeters) of the model are printed.

- [Classic](#classic)
- [Arachne](#arachne)
    - [Wall transitioning threshold angle](#wall-transitioning-threshold-angle)
    - [Wall transitioning filter margin](#wall-transitioning-filter-margin)
    - [Wall transitioning length](#wall-transitioning-length)
    - [Wall distribution count](#wall-distribution-count)
    - [Minimum wall width](#minimum-wall-width)
        - [First layer minimum wall width](#first-layer-minimum-wall-width)
    - [Minimum feature size](#minimum-feature-size)
    - [Minimum wall length](#minimum-wall-length)
    - [Maximum wall resolution](#maximum-wall-resolution)
    - [Maximum wall deviation](#maximum-wall-deviation)
    - [Sharp inner corners](#sharp-inner-corners)
- [Tango](#tango)
    - [Tango minimum line width](#tango-minimum-line-width)
    - [Tango maximum line width](#tango-maximum-line-width)
    - [Tango minimum feature size](#tango-minimum-feature-size)
    - [Tango corner type](#tango-corner-type)
    - [Tango corner walls](#tango-corner-walls)
    - [Tango corner infill depth](#tango-corner-infill-depth)
    - [Tango fill narrow spaces](#tango-fill-narrow-spaces)
    - [Tango max gap fill](#tango-max-gap-fill)
    - [Tango max surface gap fill](#tango-max-surface-gap-fill)
    - [Tango small area filling](#tango-small-area-filling)
    - [Tango wall count preference](#tango-wall-count-preference)
    - [Tango minimum inner wall length](#tango-minimum-inner-wall-length)
    - [Tango short inner walls](#tango-short-inner-walls)
    - [Tango outer wall width](#tango-outer-wall-width)

The first pictures of each generator show the same two parts, the OrcaSlicer logo at a height of 17 mm and letters 7 mm tall, sliced with 2 walls, a 0.4 mm nozzle and the default settings of each generator. Orange is the outer wall, yellow the inner wall, white gap infill, purple solid infill and red sparse infill.

## Classic

The Classic wall generator is a simple and reliable method used in many slicers. It creates as many walls as possible (limited by [Wall Loops](strength_settings_walls#wall-loops)) by extruding along the model’s perimeter using the defined [Line Width](quality_settings_line_width).
This method does not vary extrusion width and is ideal for fast, predictable slicing.

The tapered stripe and the thin parts around the eye need gap infill:

![wallgenerator-classic](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/wallgenerator-classic.png?raw=true)

In the letters, gap infill takes most of the diagonal and curved strokes:

![wallgenerator-classic-text](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/wallgenerator-classic-text.png?raw=true)

## Arachne

The Arachne wall generator dynamically adjusts extrusion width to follow the shape of the model more closely. This allows better handling of thin features and smooth transitions between wall counts.

The inner walls get wider or narrower around the eye and in the stripe:

![wallgenerator-arachne](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/wallgenerator-arachne.png?raw=true)

In the letters, the inner walls fill the strokes, but leave small gaps or dots of infill where strokes meet:

![wallgenerator-arachne-text](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/wallgenerator-arachne-text.png?raw=true)

> [!NOTE]
> [A Framework for Adaptive Width Control of Dense Contour-Parallel Toolpaths in Fused Deposition Modeling](https://www.sciencedirect.com/science/article/pii/S0010448520301007?via%3Dihub)

### Wall transitioning threshold angle

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `wall_transition_angle`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--wall-transition-angle=1`.  
Defines the maximum wedge angle (in degrees) at which the algorithm creates a transition between an even and odd number of walls. If a wedge shape exceeds this angle, no extra center wall will be added. Lowering this value reduces the number and length of center walls but may leave gaps or over-extrude.

### Wall transitioning filter margin

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `wall_transition_filter_deviation`.  
[Type](option_type#integer-float-percentage): `Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--wall-transition-filter-deviation=20%`.  
Prevents rapid switching between more or fewer walls by defining a tolerance range around the minimum wall width. The extrusion width will stay within the range:

$$
\left[ \text{Minimum Wall Width} - \text{Margin},\ 2 \times \text{Minimum Wall Width} + \text{Margin} \right]
$$

Higher values reduce transitions, travel moves, and extrusion starts/stops, but may increase extrusion variability and introduce print quality issues. Expressed as a percentage of nozzle diameter.

### Wall transitioning length

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `wall_transition_length`.  
[Type](option_type#integer-float-percentage): `Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--wall-transition-length=20%`.  
When the number of walls changes as the part becomes thinner, this sets the length allotted to split or join the wall segments. Expressed as a percentage of nozzle diameter.

### Wall distribution count

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `wall_distribution_count`.  
[Type](option_type#integer-float-percentage): `Integer`.  
[CLI Example](cli_mode#setting-overrides): `--wall-distribution-count=1`.  
Sets how many walls (counted from the center) the width variation is spread over. Lower values constrain variation to the innermost walls, keeping outer walls consistent for best surface quality.

### Minimum wall width

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `min_bead_width`.  
[Type](option_type#integer-float-percentage): `Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--min-bead-width=20%`.  
Defines the width of the wall that replaces thin features (those above the [Minimum feature size](#minimum-feature-size)). If the feature is thicker than this value, the wall will match its width. Expressed as a percentage of nozzle diameter.

#### First layer minimum wall width

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `initial_layer_min_bead_width`.  
[Type](option_type#integer-float-percentage): `Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--initial-layer-min-bead-width=20%`.  
Specifies the minimum wall width for the first layer. It is recommended to match the nozzle diameter to improve adhesion and ensure stable base walls.

[Tango](#tango) uses this setting too, in place of its [minimum line width](#tango-minimum-line-width).

The first layer of a pointed part with Tango:

| 50% | 85% | 100% |
|---|---|---|
| ![tango-first-layer-minimum-wall-width-50](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-first-layer-minimum-wall-width-50.png?raw=true) | ![tango-first-layer-minimum-wall-width-85](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-first-layer-minimum-wall-width-85.png?raw=true) | ![tango-first-layer-minimum-wall-width-100](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-first-layer-minimum-wall-width-100.png?raw=true) |

### Minimum feature size

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `min_feature_size`.  
[Type](option_type#integer-float-percentage): `Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--min-feature-size=20%`.  
Minimum width required for a model feature to be printed. Features below this value are skipped; features above it but thinner than the [Minimum Wall Width](#minimum-wall-width) are widened to match it. Expressed as a percentage of nozzle diameter.

### Minimum wall length

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `min_length_factor`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--min-length-factor=1`.  
Avoids very short or isolated wall segments that add unnecessary time.  
Increasing this value removes short unconnected walls, **improving efficiency**.

> [!NOTE]
> Top and bottom surfaces are not affected by this setting to avoid visual artifacts.
> Use the [One wall threshold](quality_settings_wall_and_surfaces#threshold) to adjust how aggressively OrcaSlicer considers a region a top surface. That option only appears when this setting exceeds 0.5, or if single-wall top surfaces are enabled.

### Maximum wall resolution

[Mode](option_mode): `Expert`.  
[Variable](built_in_placeholders_variables): `wall_maximum_resolution`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--wall-maximum-resolution=1`.  
Controls the smallest wall segment length (in mm) that Arachne keeps during wall path simplification.
Lower values preserve more small segments and curved detail, which can improve surface quality, but increase G-code size and motion complexity.
Higher values simplify paths more aggressively, producing cleaner and smaller G-code at the cost of geometric fidelity.

### Maximum wall deviation

[Mode](option_mode): `Expert`.  
[Variable](built_in_placeholders_variables): `wall_maximum_deviation`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--wall-maximum-deviation=1`.  
Defines the maximum allowed geometric error (in mm) when simplifying wall paths.
Increasing this value allows stronger simplification (smaller G-code and fewer tiny moves), but can reduce wall accuracy.
Decreasing this value keeps walls closer to the original geometry, but retains more segments.
If this setting conflicts with [Maximum wall resolution](#maximum-wall-resolution), this deviation limit takes precedence.

### Sharp inner corners

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `wall_sharp_inner_corners`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--wall-sharp-inner-corners=1`.  

> [!IMPORTANT]
> NEW FEATURE: **Arachne sharp inner corners**  
> Available in: [Nightly builds](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/nightly-builds).

Arachne rounds its walls at the inner corners of the model. Where thin walls meet, such as the dividers of a box, the ribs of a bracket or the strokes of a letter, this leaves a space in the middle that gets filled with tiny loops. They take time and add retractions.

With this option on, the walls turn sharply at those corners instead, and the space in the middle is too small for more lines. A tiny gap can remain there.

In the image, two 2 mm walls cross (top) and one meets another (bottom), with the option off (left) and on (right):

![arachne-sharp-inner-corners-off-on](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/arachne-sharp-inner-corners-off-on.png?raw=true)

It makes the biggest difference where the walls fill the whole thickness of thin parts. Where there is infill inside, the infill also gets sharper corners. Corners stay round:

- In notches no deeper than two lines.
- At very acute angles, such as the tip of an A.

Leave it off when:

- The model has inner corners but no thin walls that meet, such as a thick L-shaped part. There are no tiny loops to remove, and round corners are the smoother path: the nozzle changes direction gradually instead of braking for a sharp turn, which can cause more vibration.
- The part is very small. Without the loops, its layers can be [slowed down more for cooling](material_cooling#slow-printing-down-for-better-layer-cooling), so the print can take longer.
- The model has many shallow recesses, such as engraved text. A few short lines and retractions can be added there.

The effect depends on the thickness of the walls, so compare the estimated time and the Preview with the option off and on.

> [!TIP]
> The [Tango](#tango) wall generator is an alternative. By default it also turns sharply where thin walls meet, at very acute angles too, and rounds only the corners with a wide area of infill behind the walls. See its [corner type](#tango-corner-type).

## Tango

> [!IMPORTANT]
> NEW FEATURE: **Tango wall generator**  
> Available in: [Nightly builds](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/nightly-builds).

The Tango wall generator places the walls like [Classic](#classic), each one parallel to the previous one, and changes their width where a whole number of walls doesn't fit. Walls that would overlap get narrower, and walls that would leave a gap get wider. Thin parts are then filled by their walls, without the many short lines of gap infill that Classic needs there.

The walls fill the stripe and the thin parts around the eye, and the stripe keeps more of its pointed end:

![wallgenerator-tango](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/wallgenerator-tango.png?raw=true)

In the letters, the inner walls run through the strokes and up to the corners:

![wallgenerator-tango-text](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/wallgenerator-tango-text.png?raw=true)

Where there is room for infill, every wall keeps its [line width](quality_settings_line_width). In thinner parts:

- The inner walls change first. The outer wall only changes where there is no room for inner walls, or where they can't close the gap on their own.
- Where a thin part has ribs, the outer wall keeps its width past them and the inner walls adapt, so the surface has no bands.
- Both sides of the part get the same number of walls, so nearly all walls are closed loops.
- A part with room for only one line gets a single line along its middle. [Detect thin wall](strength_settings_walls#detect-thin-wall) is not needed.
- A short line beside a small outline, such as a serif of a small letter, prints together with it. The outline opens there, so that is where its [seam](quality_settings_seam) is.
- What the walls can't close gets a line of gap infill.

Narrow spaces are also closed in parts without infill.

Compared with [Arachne](#arachne), it prints fewer short lines and leaves less empty space between the walls, even with [Sharp inner corners](#sharp-inner-corners) turned on there. In thin parts it changes the width of the outer wall more often, though. Set the [outer wall width](#tango-outer-wall-width) to **Fixed** if that shows on the surface.

### Tango minimum line width

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `tango_min_line_width`.  
[Type](option_type#integer-float-percentage): `Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--tango-min-line-width=75%`.  
The narrowest line Tango may print where walls would overlap. Expressed as a percentage of nozzle diameter, so the default of 75% is 0.3 mm with a 0.4 mm nozzle. The first layer uses the [first layer minimum wall width](#first-layer-minimum-wall-width) instead.

- **Lower values** follow sharp tips and thin features more closely, but lines much narrower than the nozzle extrude unevenly.
- **Higher values** print lines that are easier to extrude, but the thinnest features come out wider than the model.

> [!TIP]
> Keep it a little below half of the [maximum line width](#tango-maximum-line-width). Otherwise there are thicknesses that one number of walls can't fill and that have no room for one more.

A pointed part with 2 walls:

| 50% | 75% | 100% |
|---|---|---|
| ![tango-minimum-line-width-50](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-minimum-line-width-50.png?raw=true) | ![tango-minimum-line-width-75](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-minimum-line-width-75.png?raw=true) | ![tango-minimum-line-width-100](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-minimum-line-width-100.png?raw=true) |

### Tango maximum line width

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `tango_max_line_width`.  
[Type](option_type#integer-float-percentage): `Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--tango-max-line-width=160%`.  
The widest line Tango may print to close a gap between walls. Expressed as a percentage of nozzle diameter, so the default of 160% is 0.64 mm with a 0.4 mm nozzle. Gaps that remain at this width are left to gap infill.

- **Lower values** keep the walls closer to their line width, but leave more gap infill.
- **Higher values** close more gaps, but overhangs can come out rougher.

A part that gets thicker, with 2 walls. White is gap infill and purple is solid infill:

| 120% | 160% | 200% |
|---|---|---|
| ![tango-maximum-line-width-120](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-maximum-line-width-120.png?raw=true) | ![tango-maximum-line-width-160](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-maximum-line-width-160.png?raw=true) | ![tango-maximum-line-width-200](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-maximum-line-width-200.png?raw=true) |

### Tango minimum feature size

[Mode](option_mode): `Expert`.  
[Variable](built_in_placeholders_variables): `tango_min_feature_size`.  
[Type](option_type#integer-float-percentage): `Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--tango-min-feature-size=33%`.  
The thinnest part of the model that Tango prints. Expressed as a percentage of nozzle diameter, so the default of 33% is about 0.13 mm with a 0.4 mm nozzle. Thinner parts are left out, and those above it get a line of at least the [minimum line width](#tango-minimum-line-width).

- **Lower values** keep finer details, which come out thicker than in the model.
- **Higher values** leave out details that would print poorly.

Fins of 0.1, 0.16, 0.25 and 0.42 mm with a 0.4 mm nozzle:

| 20% | 33% | 50% |
|---|---|---|
| ![tango-minimum-feature-size-20](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-minimum-feature-size-20.png?raw=true) | ![tango-minimum-feature-size-33](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-minimum-feature-size-33.png?raw=true) | ![tango-minimum-feature-size-50](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-minimum-feature-size-50.png?raw=true) |

### Tango corner type

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `tango_corner_type`.  
[Type](option_type#choice): `Choice`.  
[CLI Example](cli_mode#setting-overrides): `--tango-corner-type=automatic`.  
How the walls turn around an inner corner of the part, like the one of an L shape.

- **Sharp** turns at a point. Where thin parts meet, this leaves the fewest short lines.
- **Round** follows an arc around the corner, which is wider the deeper the wall is. This gives the smoothest motion and leaves no gaps between the walls.
- **Chamfer** cuts the corner with a short straight line. This is smoother than a sharp corner and takes fewer G-code commands than an arc.
- **Auto** (default) uses **Round** where there is a wide area of infill behind the walls (see [corner infill depth](#tango-corner-infill-depth)), and **Sharp** elsewhere, like where thin parts meet.

Outer corners always stay sharp.

The similar option of Arachne is [Sharp inner corners](#sharp-inner-corners), which applies to the whole model, while **Auto** decides at each corner.

> [!NOTE]
> **Round** and **Chamfer** also apply where thin parts meet. They leave a small hole there, which is closed with a small loop, or with solid infill if it is large. Where only gap infill could close it, the curve is made smaller instead. Use **Auto** or **Sharp** to avoid it.

|  | Sharp | Round | Chamfer | Auto |
|---|---|---|---|---|
| Infill behind the walls | ![tango-corner-type-infill-sharp](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-corner-type-infill-sharp.png?raw=true) | ![tango-corner-type-infill-round](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-corner-type-infill-round.png?raw=true) | ![tango-corner-type-infill-chamfer](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-corner-type-infill-chamfer.png?raw=true) | ![tango-corner-type-infill-auto](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-corner-type-infill-auto.png?raw=true) |
| Thin parts | ![tango-corner-type-thin-sharp](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-corner-type-thin-sharp.png?raw=true) | ![tango-corner-type-thin-round](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-corner-type-thin-round.png?raw=true) | ![tango-corner-type-thin-chamfer](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-corner-type-thin-chamfer.png?raw=true) | ![tango-corner-type-thin-auto](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-corner-type-thin-auto.png?raw=true) |

### Tango corner walls

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `tango_corner_walls`.  
[Type](option_type#choice): `Choice`.  
[CLI Example](cli_mode#setting-overrides): `--tango-corner-walls=inner_walls`.  
The walls that get round or chamfered corners. It has no effect if the [corner type](#tango-corner-type) is **Sharp**.

- **Inner walls** keeps the outer wall sharp.
- **All walls** also changes the outer wall. The corner of the part keeps its shape, as the wall turns around it.

With the corner type set to **Round**. Orange is the outer wall:

| Inner walls | All walls |
|---|---|
| ![tango-corner-walls-inner](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-corner-walls-inner.png?raw=true) | ![tango-corner-walls-all](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-corner-walls-all.png?raw=true) |

### Tango corner infill depth

[Mode](option_mode): `Expert`.  
[Variable](built_in_placeholders_variables): `tango_corner_infill_depth`.  
[Type](option_type#integer-float-percentage): `Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--tango-corner-infill-depth=600%`.  
With the [corner type](#tango-corner-type) set to **Auto**, a corner is round if the area of infill behind its walls is at least this deep. Other corners stay sharp. Expressed as a percentage of nozzle diameter, so the default of 600% is 2.4 mm with a 0.4 mm nozzle.

- **Lower values** round more corners, but can leave tiny loops where narrow strips of infill meet.
- **Higher values** keep more corners sharp.

A part with a wide and a narrow area of infill. At 300% the corners beside both are round, at 600% only the one beside the wide area, and at 1500% none:

| 300% | 600% | 1500% |
|---|---|---|
| ![tango-corner-infill-depth-300](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-corner-infill-depth-300.png?raw=true) | ![tango-corner-infill-depth-600](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-corner-infill-depth-600.png?raw=true) | ![tango-corner-infill-depth-1500](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-corner-infill-depth-1500.png?raw=true) |

### Tango fill narrow spaces

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `tango_fill_narrow_spaces`.  
[Type](option_type#choice): `Choice`.  
[CLI Example](cli_mode#setting-overrides): `--tango-fill-narrow-spaces=with_walls`.  
What fills the narrow space that is left between the innermost walls where all of them fit.

- **Walls** closes it with wider walls and [gap infill](#tango-max-gap-fill). Thin parts print solid and with fewer short lines.
- **Infill** keeps the walls at their line width as soon as there is room for one more line between them, and infill gets the space, as with Arachne. This takes less material, but at a low density infill may not print anything in the narrowest places.

Parts too thin for all the walls print the same with both. Areas smaller than the [minimum sparse infill threshold](strength_settings_advanced#minimum-sparse-infill-threshold) are solid with both too.

A gear with 2 walls:

| Walls | Infill |
|---|---|
| ![tango-fill-narrow-spaces-walls](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-fill-narrow-spaces-walls.png?raw=true) | ![tango-fill-narrow-spaces-infill](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-fill-narrow-spaces-infill.png?raw=true) |

### Tango max gap fill

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `tango_max_gap_fill_width`.  
[Type](option_type#integer-float-percentage): `Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--tango-max-gap-fill-width=160%`.  
Where all the walls fit, they can still leave a strip in the middle of the part that is too narrow for good infill. A strip narrower than this value is closed: the walls get wider, up to the [maximum line width](#tango-maximum-line-width), and a single line of gap infill takes what they can't close. Wider strips are left to infill. Expressed as a percentage of nozzle diameter.

Set it to `0` to leave these strips to infill, which may not print anything in them at a low density. Gaps that infill can't reach are always left to gap infill. It has no effect if [narrow spaces](#tango-fill-narrow-spaces) are filled with infill.

> [!NOTE]
> [Filter out tiny gaps](strength_settings_infill#filter-out-tiny-gaps) applies to these lines too. A strip whose line is filtered out stays empty.

A part that gets thicker, with 2 walls. At 0% its thin end stays open:

| 0% | 160% |
|---|---|
| ![tango-maximum-gap-fill-width-0](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-maximum-gap-fill-width-0.png?raw=true) | ![tango-maximum-gap-fill-width-160](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-maximum-gap-fill-width-160.png?raw=true) |

### Tango max surface gap fill

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `tango_max_surface_gap_fill_width`.  
[Type](option_type#integer-float-percentage): `Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--tango-max-surface-gap-fill-width=0%`.  
The [max gap fill](#tango-max-gap-fill) for strips on a top or bottom surface. Expressed as a percentage of nozzle diameter.

- **0** gives these strips the [surface pattern](strength_settings_top_bottom_shells#surface-pattern), like the rest of the surface. Narrow strips are then printed as many short lines.
- **Higher values** close more of them with a single line of gap infill, which prints faster but looks different from the surface around it.

Where only part of a strip is on a surface, only that part uses this value. It has no effect on surfaces without [shell layers](strength_settings_top_bottom_shells). Gaps that infill can't reach are always left to gap infill.

A top surface with one wall, with strips of different widths. White is gap infill:

| 0% | 160% |
|---|---|
| ![tango-maximum-surface-gap-fill-width-0](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-maximum-surface-gap-fill-width-0.png?raw=true) | ![tango-maximum-surface-gap-fill-width-160](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-maximum-surface-gap-fill-width-160.png?raw=true) |

### Tango small area filling

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `tango_small_areas`.  
[Type](option_type#choice): `Choice`.  
[CLI Example](cli_mode#setting-overrides): `--tango-small-areas=solid_infill`.  
What fills an area inside the walls that is smaller than the [minimum sparse infill threshold](strength_settings_advanced#minimum-sparse-infill-threshold).

- **Solid infill** is the same as with the other wall generators.
- **Inner walls** fills it with more inner walls up to its middle, and also areas too narrow for infill. This prints fewer short lines, but adds loops. Those under the [minimum inner wall length](#tango-minimum-inner-wall-length) are combined or removed. Top and bottom surfaces, bridges and areas above sparse infill still get infill.

Round parts too small for sparse infill, with 3 walls:

| Solid infill | Inner walls |
|---|---|
| ![tango-small-area-filling-solid-infill](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-small-area-filling-solid-infill.png?raw=true) | ![tango-small-area-filling-inner-walls](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-small-area-filling-inner-walls.png?raw=true) |

### Tango wall count preference

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `tango_wall_count_preference`.  
[Type](option_type#choice): `Choice`.  
[CLI Example](cli_mode#setting-overrides): `--tango-wall-count-preference=fewest`.  
How many inner walls fill a part that is too thin for all the [wall loops](strength_settings_walls#wall-loops).

- **Fewest** uses as few as the [maximum line width](#tango-maximum-line-width) allows. This prints fewer and wider lines.
- **Balanced** uses the number that keeps them closest to their line width.
- **Most** uses as many as the [minimum line width](#tango-minimum-line-width) allows. This prints more and narrower lines, which takes longer.

It only makes a difference with three or more wall loops, and at most thicknesses the choices still print the same.

A 2.95 mm thick ring with a 2.62 mm thick bar across it, with 4 walls:

| Fewest | Balanced | Most |
|---|---|---|
| ![tango-wall-count-preference-fewest](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-wall-count-preference-fewest.png?raw=true) | ![tango-wall-count-preference-balanced](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-wall-count-preference-balanced.png?raw=true) | ![tango-wall-count-preference-most](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-wall-count-preference-most.png?raw=true) |

### Tango minimum inner wall length

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `tango_min_inner_wall_length`.  
[Type](option_type#integer-float-percentage): `Float or Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--tango-min-inner-wall-length=1000%`.  
Inner walls shorter than this are combined with a longer one or removed, as set in [short inner walls](#tango-short-inner-walls). It can be a length in mm or a percentage of the diameter of the nozzle that prints the inner walls. The default of `1000%` is 4 mm with a 0.4 mm nozzle.

Set it to `0` to print every inner wall on its own.

A bar with teeth, with 3 walls. At 0 each tooth has a short inner wall of its own:

| 0 | 1000% |
|---|---|
| ![tango-minimum-inner-wall-length-0](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-minimum-inner-wall-length-0.png?raw=true) | ![tango-short-inner-walls-combine](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-short-inner-walls-combine.png?raw=true) |

### Tango short inner walls

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `tango_short_inner_walls`.  
[Type](option_type#choice): `Choice`.  
[CLI Example](cli_mode#setting-overrides): `--tango-short-inner-walls=combine`.  
What happens to the inner walls that are shorter than the [minimum inner wall length](#tango-minimum-inner-wall-length).

- **Combine** prints a short wall together with the longer one beside it. The longer wall turns aside and runs around the short one on its way, which saves starts and stops. A short wall without a longer one beside it prints on its own.
- **Remove** doesn't print them. Infill takes the place of those around it, and the others leave an empty space inside the part.

> [!WARNING]
> **Remove** makes the part weaker where it leaves an empty space, and more so with a longer minimum inner wall length.

Walls around holes and on top and bottom surfaces are never removed. They are combined instead.

The same bar:

| Combine | Remove |
|---|---|
| ![tango-short-inner-walls-combine](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-short-inner-walls-combine.png?raw=true) | ![tango-short-inner-walls-remove](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-short-inner-walls-remove.png?raw=true) |

### Tango outer wall width

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `tango_outer_wall_width`.  
[Type](option_type#choice): `Choice`.  
[CLI Example](cli_mode#setting-overrides): `--tango-outer-wall-width=steady`.  
How much the outer wall may change its width in thin parts. Parts too thin for two outer walls side by side always adapt.

- **Adaptive:** It changes wherever that closes a gap.
- **Steady:** Where a thin part changes for a short way, as at a rib, the outer wall keeps its width and the inner walls adapt. This avoids bands on the surface, but can leave tiny gaps inside the part.
- **Fixed:** It keeps its line width, and only the inner walls adapt. This gives the most even surface, as the extruder needs a moment to follow a change of the flow. It prints more gap infill and short lines, and leaves gaps too thin for gap infill open.

A wall that is 1.2 to 1.6 mm thick, with 2 walls:

| Adaptive | Steady | Fixed |
|---|---|---|
| ![tango-outer-wall-width-adaptive](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-outer-wall-width-adaptive.png?raw=true) | ![tango-outer-wall-width-steady](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-outer-wall-width-steady.png?raw=true) | ![tango-outer-wall-width-fixed](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/tango-outer-wall-width-fixed.png?raw=true) |
