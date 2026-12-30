# Wall Generator

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `wall_generator`.  
[Type](option_type#choice): `Choice`.  
[Options](option_type#choice): `classic, arachne, argentum`.  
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
- [Argentum](#argentum)
    - [Argentum minimum line width](#argentum-minimum-line-width)
    - [Argentum maximum line width](#argentum-maximum-line-width)
    - [Argentum fill narrow spaces](#argentum-fill-narrow-spaces)
    - [Argentum maximum gap fill width](#argentum-maximum-gap-fill-width)
    - [Argentum maximum surface gap fill width](#argentum-maximum-surface-gap-fill-width)
    - [Argentum small area filling](#argentum-small-area-filling)
    - [Argentum wall count preference](#argentum-wall-count-preference)
    - [Argentum minimum inner wall length](#argentum-minimum-inner-wall-length)
    - [Argentum corner type](#argentum-corner-type)
    - [Argentum apply corner type to](#argentum-apply-corner-type-to)

## Classic

The Classic wall generator is a simple and reliable method used in many slicers. It creates as many walls as possible (limited by [Wall Loops](strength_settings_walls#wall-loops)) by extruding along the model’s perimeter using the defined [Line Width](quality_settings_line_width).
This method does not vary extrusion width and is ideal for fast, predictable slicing.

![wallgenerator-classic](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/wallgenerator-classic.png?raw=true)

## Arachne

The Arachne wall generator dynamically adjusts extrusion width to follow the shape of the model more closely. This allows better handling of thin features and smooth transitions between wall counts.

![wallgenerator-arachne](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/wallgenerator-arachne.png?raw=true)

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

## Argentum

> [!IMPORTANT]
> NEW FEATURE: **Argentum wall generator**  
> Available in: [Nightly builds](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/nightly-builds).

The Argentum wall generator places the walls like [Classic](#classic), each one parallel to the previous one, and changes their width where a whole number of walls doesn't fit. Walls that would overlap get narrower, and walls that would leave a gap get wider. Thin parts are then filled by their walls, without the many short lines of gap infill that Classic needs there.

![wallgenerator-argentum](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/wallgenerator-argentum.png?raw=true)

Where there is room for infill, every wall keeps its [line width](quality_settings_line_width). In thinner parts:

- The inner walls change first. The outer wall only changes where there is no room for inner walls, or where they can't close the gap on their own.
- Both sides of the part get the same number of walls, so nearly all walls are closed loops.
- A part with room for only one line gets a single line along its middle. [Detect thin wall](strength_settings_walls#detect-thin-wall) is not needed.
- A short line beside a small outline, such as a serif of a small letter, prints together with it. The outline opens there, so that is where its [seam](quality_settings_seam) is.
- What the walls can't close gets a line of gap infill.

Narrow spaces are also closed in parts without infill.

Compared with [Arachne](#arachne), it prints fewer short lines, leaves less empty space between the walls and has fewer settings. In thin parts it changes the width of the outer wall more often, though.

### Argentum minimum line width

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `argentum_min_line_width`.  
[Type](option_type#integer-float-percentage): `Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--argentum-min-line-width=75%`.  
The narrowest line Argentum may print where walls would overlap. Expressed as a percentage of nozzle diameter, so the default of 75% is 0.3 mm with a 0.4 mm nozzle.

- **Lower values** follow sharp tips and thin features more closely, but lines much narrower than the nozzle extrude unevenly.
- **Higher values** print lines that are easier to extrude, but the thinnest features come out wider than the model.

> [!TIP]
> Keep it a little below half of the [maximum line width](#argentum-maximum-line-width). Otherwise there are thicknesses that one number of walls can't fill and that have no room for one more.

### Argentum maximum line width

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `argentum_max_line_width`.  
[Type](option_type#integer-float-percentage): `Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--argentum-max-line-width=160%`.  
The widest line Argentum may print to close a gap between walls. Expressed as a percentage of nozzle diameter, so the default of 160% is 0.64 mm with a 0.4 mm nozzle. Gaps that remain at this width are left to gap infill.

- **Lower values** keep the walls closer to their line width, but leave more gap infill.
- **Higher values** close more gaps, but overhangs can come out rougher.

### Argentum fill narrow spaces

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `argentum_fill_narrow_spaces`.  
[Type](option_type#choice): `Choice`.  
[CLI Example](cli_mode#setting-overrides): `--argentum-fill-narrow-spaces=with_walls`.  
What fills the narrow space that is left between the innermost walls where all of them fit.

- **Walls** closes it with wider walls and [gap infill](#argentum-maximum-gap-fill-width). Thin parts print solid and with fewer short lines.
- **Infill** keeps the walls at their line width as soon as there is room for one more line between them, and infill gets the space, as with Arachne. This takes less material, but at a low density infill may not print anything in the narrowest places.

Parts too thin for all the walls print the same with both. Areas smaller than the [minimum sparse infill threshold](strength_settings_advanced#minimum-sparse-infill-threshold) are solid with both too.

![argentum-fill-narrow-spaces](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/argentum-fill-narrow-spaces.png?raw=true)

### Argentum maximum gap fill width

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `argentum_max_gap_fill_width`.  
[Type](option_type#integer-float-percentage): `Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--argentum-max-gap-fill-width=160%`.  
Where all the walls fit, they can still leave a strip in the middle of the part that is too narrow for good infill. A strip narrower than this value is closed with a single line of gap infill, and wider ones are left to infill. Expressed as a percentage of nozzle diameter.

Set it to `0` to leave these strips to infill, which may not print anything in them at a low density. Gaps that infill can't reach are always left to gap infill. It has no effect if [narrow spaces](#argentum-fill-narrow-spaces) are filled with infill.

> [!NOTE]
> [Filter out tiny gaps](strength_settings_infill#filter-out-tiny-gaps) applies to these lines too. A strip whose line is filtered out stays empty.

### Argentum maximum surface gap fill width

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `argentum_max_surface_gap_fill_width`.  
[Type](option_type#integer-float-percentage): `Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--argentum-max-surface-gap-fill-width=0%`.  
The [maximum gap fill width](#argentum-maximum-gap-fill-width) for strips on a top or bottom surface. Expressed as a percentage of nozzle diameter.

- **0** gives these strips the [surface pattern](strength_settings_top_bottom_shells#surface-pattern), like the rest of the surface. Narrow strips are then printed as many short lines.
- **Higher values** close more of them with a single line of gap infill, which prints faster but looks different from the surface around it.

Where only part of a strip is on a surface, only that part uses this value. It has no effect on surfaces without [shell layers](strength_settings_top_bottom_shells). Gaps that infill can't reach are always left to gap infill.

![argentum-maximum-surface-gap-fill-width](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/argentum-maximum-surface-gap-fill-width.png?raw=true)

### Argentum small area filling

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `argentum_small_areas`.  
[Type](option_type#choice): `Choice`.  
[CLI Example](cli_mode#setting-overrides): `--argentum-small-areas=solid_infill`.  
What fills an area inside the walls that is smaller than the [minimum sparse infill threshold](strength_settings_advanced#minimum-sparse-infill-threshold).

- **Solid infill** is the same as with the other wall generators.
- **Inner walls** fills it with more inner walls up to its middle, and also areas too narrow for infill. This prints fewer short lines, but adds loops. Short ones are joined as set in the [minimum inner wall length](#argentum-minimum-inner-wall-length). Top and bottom surfaces, bridges and areas above sparse infill still get infill.

![argentum-small-area-filling](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/argentum-small-area-filling.png?raw=true)

### Argentum wall count preference

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `argentum_wall_count_preference`.  
[Type](option_type#choice): `Choice`.  
[CLI Example](cli_mode#setting-overrides): `--argentum-wall-count-preference=fewest`.  
How many inner walls fill a part that is too thin for all the [wall loops](strength_settings_walls#wall-loops).

- **Fewest** uses as few as the [maximum line width](#argentum-maximum-line-width) allows. This prints fewer and wider lines.
- **Balanced** uses the number that keeps them closest to their line width.
- **Most** uses as many as the [minimum line width](#argentum-minimum-line-width) allows. This prints more and narrower lines, which takes longer.

It only makes a difference with three or more wall loops, and at most thicknesses the choices still print the same.

![argentum-wall-count-preference](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/argentum-wall-count-preference.png?raw=true)

### Argentum minimum inner wall length

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `argentum_min_inner_wall_length`.  
[Type](option_type#integer-float-percentage): `Float or Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--argentum-min-inner-wall-length=1000%`.  
An inner wall shorter than this isn't printed on its own if there is a longer one beside it. Instead, the longer wall turns aside and runs around the short one on its way, which saves starts and stops. It can be a length in mm or a percentage of the diameter of the nozzle that prints the inner walls. The default of `1000%` is 4 mm with a 0.4 mm nozzle.

Set it to `0` to print every inner wall on its own.

![argentum-minimum-inner-wall-length](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/argentum-minimum-inner-wall-length.png?raw=true)

### Argentum corner type

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `argentum_corner_type`.  
[Type](option_type#choice): `Choice`.  
[CLI Example](cli_mode#setting-overrides): `--argentum-corner-type=automatic`.  
How the walls turn around an inner corner of the part, like the one of an L shape.

- **Sharp** turns at a point. Where thin parts meet, this leaves the fewest short lines.
- **Round** follows an arc around the corner, which is wider the deeper the wall is. This gives the smoothest motion and leaves no gaps between the walls.
- **Chamfer** cuts the corner with a short straight line. This is smoother than a sharp corner and takes fewer G-code commands than an arc.
- **Auto** chooses the type for each corner:
  - With infill behind the walls, it uses the type that takes the least time at the speed, acceleration and jerk (or junction deviation) of the walls. If there is no difference, it uses **Round**.
  - Between thin parts, it uses **Sharp**.

Outer corners always stay sharp.

> [!NOTE]
> **Round** and **Chamfer** also apply where thin parts meet. They leave a small hole there, which is closed with a small loop or gap infill, or with solid infill if it is large. Use **Auto** or **Sharp** to avoid it.

![argentum-corner-type-auto](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/argentum-corner-type-auto.png?raw=true)

![argentum-corner-type](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/WallGenerator/argentum-corner-type.png?raw=true)

### Argentum apply corner type to

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `argentum_corner_walls`.  
[Type](option_type#choice): `Choice`.  
[CLI Example](cli_mode#setting-overrides): `--argentum-corner-walls=inner_walls`.  
The walls that get round or chamfered corners. It has no effect if the [corner type](#argentum-corner-type) is **Sharp**.

- **Inner walls** keeps the outer wall sharp.
- **All walls** also changes the outer wall. The corner of the part keeps its shape, as the wall turns around it.
