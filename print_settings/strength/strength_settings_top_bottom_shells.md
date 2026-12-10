# Top and Bottom Shells

Controls how the top and bottom solid layers (shells) are generated.

![top-bottom-shells](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/top-bottom-shells/top-bottom-shells.png?raw=true)

- [Shell Layers](#shell-layers)
- [Shell Thickness](#shell-thickness)
- [Paint Penetration Layers](#paint-penetration-layers)
- [Surface Density](#surface-density)
- [Infill/Wall Overlap](#infillwall-overlap)
- [Surface Pattern](#surface-pattern)
- [Surface Expansion](#surface-expansion)
    - [Surface Expansion Margin](#surface-expansion-margin)
    - [Surface Expansion Direction](#surface-expansion-direction)
    - [Surface Expansion and Only One Wall](#surface-expansion-and-only-one-wall)
- [Center Surface Pattern On](#center-surface-pattern-on)
- [Fill Order](#fill-order)
- [Global Fill](#global-fill)

## Shell Layers

[Mode](option_mode): `Simple`.  
[Variables](built_in_placeholders_variables): `top_shell_layers`, `bottom_shell_layers`.  
[Type](option_type#integer-float-percentage): `Integer`.  
[CLI Example](cli_mode#setting-overrides): `--top-shell-layers=1` (same pattern for the other variables above).  
This is the number of solid shell layers, including the surface layer.  
When the thickness calculated from this value is less than [shell thickness](#shell-thickness), the shell layers will be increased.

These layers are printed over the [sparse infill](strength_settings_infill), so increasing **shell layers** will increase overall part strength and top surface quality.
It's usually recommended to have at least 3 shell layers for most prints.

## Shell Thickness

[Mode](option_mode): `Simple`.  
[Variables](built_in_placeholders_variables): `top_shell_thickness`, `bottom_shell_thickness`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--top-shell-thickness=1` (same pattern for the other variables above).  
The number of solid layers is increased during slicing if the thickness calculated from shell layers is thinner than this value. This avoids having too thin a shell when layer height is small.  
0 means this setting is disabled and shell thickness is determined entirely by [shell layers](#shell-layers).

## Paint Penetration Layers

[Mode](option_mode): `Advanced`.  
[Variables](built_in_placeholders_variables): `top_color_penetration_layers`, `bottom_color_penetration_layers`.  
[Type](option_type#integer-float-percentage): `Integer`.  
[CLI Example](cli_mode#setting-overrides): `--top-color-penetration-layers=1` (same pattern for the other variables above).  

When a top or bottom surface is painted with [Color Painting](prepare_color_painting), its color is also printed in the layers under a painted top surface and over a painted bottom surface, so the filament behind the paint doesn't show through. This is the number of layers that take the color, including the surface layer.  
Each layer further from the surface is colored about two line widths narrower than the one before, so the color tapers into the model instead of reaching its walls.

- **0:** uses the [Shell Layers](#shell-layers) count. This is the default, and how painted surfaces were always printed before this setting existed.
- **Lower values:** keep a thick shell for strength while printing fewer layers in the painted color, saving a filament change and its purge on each layer left out.
- **Higher values:** give a deeper, more saturated color, which helps with translucent or light filaments that let the layers behind them show through.

> [!WARNING]
> Keep the value within the shell, which is the larger of [Shell Layers](#shell-layers) and the layers needed to reach [Shell Thickness](#shell-thickness). A larger value also colors the [sparse infill](strength_settings_infill) under or over the painted area, adding filament changes where they can't be seen.

## Surface Density

[Mode](option_mode): `Simple`.  
[Variables](built_in_placeholders_variables): `top_surface_density`, `bottom_surface_density`.  
[Type](option_type#integer-float-percentage): `Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--top-surface-density=20%` (same pattern for the other variables above).  
This setting controls the density of the top and bottom surfaces. A value of 100% means a solid surface, while lower values create a sparse surface.  
This can be used for aesthetic purposes, improving grip or creating interfaces.

## Infill/Wall Overlap

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `top_bottom_infill_wall_overlap`.  
[Type](option_type#integer-float-percentage): `Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--top-bottom-infill-wall-overlap=20%`.  
The top solid infill area is slightly enlarged to overlap with walls for better bonding and to minimize pinholes where the infill meets the walls.  
A value of 25-30% is a good starting point. The percentage value is approximately relative to the inner wall line width. More precisely, it is relative to half the inner wall line spacing plus half the internal solid infill line spacing with the [Classic](quality_settings_wall_generator#classic) wall generator, and to the inner wall line spacing with [Arachne](quality_settings_wall_generator#arachne) (the outer wall line spacing in both cases where only one wall is printed).

> [!TIP]
> Check [Monotonic line](strength_settings_patterns#monotonic-line) to learn about its overlap differences with [Monotonic](strength_settings_patterns#monotonic) and [Rectilinear](strength_settings_patterns#rectilinear).

## Surface Pattern

[Mode](option_mode): `Simple`.  
[Variables](built_in_placeholders_variables): `top_surface_pattern`, `bottom_surface_pattern`.  
[Type](option_type#choice): `Choice`.  
[Options](option_type#choice): `monotonic, monotonicline, rectilinear, alignedrectilinear, concentric, contourconcentric, spiralinset, hilbertcurve, archimedeanchords, octagramspiral`.  
[CLI Example](cli_mode#setting-overrides): `--top-surface-pattern=monotonic` (same pattern for the other variables above).  
This setting controls the pattern of the surfaces.  
If [Shell Layers](#shell-layers) is greater than 1, the surface pattern will be applied to the outermost shell layer only and the rest will use [Internal Solid Infill Pattern](strength_settings_infill#internal-solid-infill).

> [!TIP]
> See [Infill Patterns Wiki List](strength_settings_patterns) with **detailed specifications**, including their strengths and weaknesses.

The surface patterns are:

- **[Concentric](strength_settings_patterns#concentric)**
- **[Contour Concentric](strength_settings_patterns#contour-concentric)**
- **[Rectilinear](strength_settings_patterns#rectilinear)**
- **[Monotonic](strength_settings_patterns#monotonic)**
- **[Monotonic line](strength_settings_patterns#monotonic-line)**: usually recommended for top surfaces.
- **[Aligned Rectilinear](strength_settings_patterns#aligned-rectilinear)**
- **[Spiral Inset](strength_settings_patterns#spiral-inset)**
- **[Hilbert Curve](strength_settings_patterns#hilbert-curve)**
- **[Archimedean Chords](strength_settings_patterns#archimedean-chords)**
- **[Octagram Spiral](strength_settings_patterns#octagram-spiral)**

> [!TIP]
> Enable [Align directions to model](strength_settings_advanced#align-directions-to-model) to make the top/bottom surface fill direction follow the model's orientation on the build plate.

## Surface Expansion

[Mode](option_mode): `Advanced`.  
[Variables](built_in_placeholders_variables): `top_surface_expansion`, `bottom_surface_expansion`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--top-surface-expansion=1`.  

Expands the top surfaces by this distance (in mm) to connect distinct top surfaces and fill the gaps left where a feature rises through them.  
This is useful when the top surface is interrupted by a raised feature, such as text or a boss on a plane, or when overlapping objects would otherwise split it: expanding the surface removes the holes beneath these features, keeps the top-surface pattern uninterrupted, and anchors the solid infill for a cleaner finish when printing on top. It also improves [concentric](strength_settings_patterns#concentric) top surfaces, whose pattern would otherwise be broken up by those small holes.  
The expansion is applied to the original top surface, before any other processing such as bridging or overhang detection. Set to `0` to disable it.

- **Original**

![surface_expansion_original](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/top-bottom-shells/surface_expansion_original.png?raw=true)

- **Expanded by 5 mm**

![surface_expansion_direction_inward_and_outward](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/top-bottom-shells/surface_expansion_direction_inward_and_outward.png?raw=true)

- Improved [concentric](strength_settings_patterns#concentric) top surface.
    - Before:![surface_expansion_concentric_before](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/top-bottom-shells/surface_expansion_concentric_before.png?raw=true)
    - After:![surface_expansion_concentric_after](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/top-bottom-shells/surface_expansion_concentric_after.png?raw=true)

> [!NOTE]
> Surface expansion needs a top solid surface to grow. It does nothing when [Shell Layers](#shell-layers) is `0` (the top surfaces are then treated as internal) or when [Surface Density](#surface-density) is `0%` (the top surface is left unfilled).

> [!IMPORTANT]
> NEW FEATURE: **Bottom surface expansion**  
> Available in: [Nightly builds](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/nightly-builds).

**Bottom surface expansion** does the same for the bottom surfaces above the first layer, bridges included. It grows them over the part they rest on, such as the posts under a plate or the block under a ledge, so the bottom or bridge infill runs across that part as one continuous layer anchored on it, instead of stopping at its edge.  
A bottom surface never grows into a top surface, and the strip each layer of an overhanging slope steps out by, narrower than two infill lines, is not grown. It needs bottom [Shell Layers](#shell-layers) above `0`.

### Surface Expansion Margin

[Mode](option_mode): `Advanced`.  
[Variables](built_in_placeholders_variables): `top_surface_expansion_margin`, `bottom_surface_expansion_margin`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--top-surface-expansion-margin=1`.  
Using [Surface Expansion](#surface-expansion) may cause a surface that did not previously touch the model's outer walls to now reach them, which can create contraction marks (such as a hull line) on the outer walls.  
Adding a margin (in mm) keeps the expansion away from the walls where possible, so no hull line is created. The example below uses a 5 mm expansion with a 2 mm margin — compare it with the 5 mm expansion above, which reaches the walls.

The margin is the real clearance left between the expanded top surface and the walls, so it is measured from the band the walls occupy. When [Only one wall](quality_settings_wall_and_surfaces#only-one-wall) on top surfaces is enabled, that band is a single wall, since that is all that remains over a top surface. The bottom margin works the same way, with *Only one wall on bottom surfaces*.

![surface_expansion_margin](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/top-bottom-shells/surface_expansion_margin.png?raw=true)

### Surface Expansion Direction

[Mode](option_mode): `Advanced`.  
[Variables](built_in_placeholders_variables): `top_surface_expansion_direction`, `bottom_surface_expansion_direction`.  
[Type](option_type#choice): `Choice`.  
[Options](option_type#choice): `inward_and_outward, inward, outward`.  
[CLI Example](cli_mode#setting-overrides): `--top-surface-expansion-direction=inward_and_outward`.  
Direction in which the [Surface Expansion](#surface-expansion) grows:

- **Inward:** grows into the holes and gaps left by features rising from the middle of a top surface.
  ![surface_expansion_direction_inward](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/top-bottom-shells/surface_expansion_direction_inward.png?raw=true)
- **Outward:** grows the outer edge of the surface, connecting surfaces separated by features that can divide a surface, such as a lattice pattern.
  ![surface_expansion_direction_outward](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/top-bottom-shells/surface_expansion_direction_outward.png?raw=true)
- **Inward and Outward:** does both. This is the default.
  ![surface_expansion_direction_inward_and_outward](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/top-bottom-shells/surface_expansion_direction_inward_and_outward.png?raw=true)

For the bottom surface expansion, **Inward** grows into the holes left by the parts a bottom surface rests on, such as posts under a plate, and **Outward** grows the edge of the surface further over the part it rests on.

### Surface Expansion and Only One Wall

[Only one wall](quality_settings_wall_and_surfaces#only-one-wall) on top surfaces keeps a single wall where a top surface is detected. With more than one [wall loop](strength_settings_walls#wall-loops), the remaining inner walls are rerouted around the top surface, which can ring a feature with walls that are not needed, and cut up — or overlap with — an expanded top surface.

When **Surface Expansion** is in use, those inner walls are removed over the top surface instead, so the expanded surface stays continuous and the pattern is not interrupted:

- **[Classic](quality_settings_wall_generator#classic)** wall generator: the inner walls running over the top are dropped whole. The space they leave is taken by the expanded top surface, and whatever it does not cover becomes [internal solid infill](strength_settings_infill#internal-solid-infill) with [Ensure vertical shell thickness](strength_settings_advanced#ensure-vertical-shell-thickness) set to **All** (the default), or sparse infill with the other options.
- **[Arachne](quality_settings_wall_generator#arachne)** wall generator: the inner walls are cut instead of dropped, so only the part running over the top surface is removed and the rest is kept where the geometry continues upward.

> [!NOTE]
> This behavior needs a top fill that can actually take that space. With **Surface Expansion** at `0` or [Surface Density](#surface-density) at `0%`, the inner walls are still rerouted around the top surface, preserving the internal support.

## Center Surface Pattern On

[Mode](option_mode): `Expert`.  
[Variable](built_in_placeholders_variables): `center_of_surface_pattern`.  
[Type](option_type#choice): `Choice`.  
[Options](option_type#choice): `each_surface, each_model, each_assembly`.  
[CLI Example](cli_mode#setting-overrides): `--center-of-surface-pattern=each_surface`.  

Chooses where the centering point of centered top/bottom surface patterns ([Archimedean Chords](strength_settings_patterns#archimedean-chords), [Octagram Spiral](strength_settings_patterns#octagram-spiral)) is placed.  
By default these patterns are centered individually on each surface, which does not keep the pattern continuous across a whole product — a drawback for some artistic prints where the surfaces should read as one piece. This setting widens the scope of the shared center:

- **Each Surface:** centers the pattern on every individual surface region, so each island is symmetric on its own. This is the default.

![center_of_surface_pattern_each_surface](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/top-bottom-shells/center_of_surface_pattern_each_surface.png?raw=true)

- **Each Model:** combines all the surfaces of one model — or each shape in the assembly — under a single center. Parts that touch or overlap share one center; parts detached from the rest each get their own.

![center_of_surface_pattern_each_model](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/top-bottom-shells/center_of_surface_pattern_each_model.png?raw=true)

- **Each Assembly:** all the surfaces of the assembly fall under a single shared center. Well suited for articulated models that should keep one continuous pattern across their parts.

![center_of_surface_pattern_each_assembly](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/top-bottom-shells/center_of_surface_pattern_each_assembly.png?raw=true)

## Fill Order

[Mode](option_mode): `Advanced`.  
[Variables](built_in_placeholders_variables): `top_surface_fill_order`, `bottom_surface_fill_order`.  
[Type](option_type#choice): `Choice`.  
[Options](option_type#choice): `default, outward, inward`.  
[CLI Example](cli_mode#setting-overrides): `--top-surface-fill-order=default` (same pattern for the other variables above).  

Direction in which the top and bottom surfaces are filled when using a center-based pattern ([Concentric](strength_settings_patterns#concentric), [Contour Concentric](strength_settings_patterns#contour-concentric), [Spiral Inset](strength_settings_patterns#spiral-inset), [Archimedean Chords](strength_settings_patterns#archimedean-chords), [Octagram Spiral](strength_settings_patterns#octagram-spiral)). The spirals/rings are then deposited consistently inward or outward instead of following the default shortest path.

![fill-order](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/directions/fill-order.jpg?raw=true)

- **Default:** uses shortest-path ordering, which may run in either direction.
- **Outward:** starts at the center of the surface, so any excess material is pushed towards the edge where it is least visible. Preferred for **top** surfaces, as it hides small imperfections better.
- **Inward:** starts at the edge and ends with the tight curves at the center. Preferred for **bottom** surfaces, as starting each surface with the wider outer curves improves first layer adhesion on build plates where the tight curves at the center may not stick.

## Global Fill

[Mode](option_mode): `Advanced`.  
[Variables](built_in_placeholders_variables): `top_surface_global_fill`, `bottom_surface_global_fill`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--top-surface-global-fill=1` (same pattern for the other variables above).  

> [!IMPORTANT]
> NEW FEATURE: **Global fill**  
> Available in: [Nightly builds](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/nightly-builds).

Fills each surface in a single sweep across its holes, instead of filling the areas around the holes one after the other.

Normally, a hole splits a surface into areas: the nozzle fills one side of the hole, then goes back for the other. A visible line can remain where two areas meet. With global fill, the nozzle moves from one end of the surface to the other and travels over the holes, so there are no areas to join.

Top and bottom surfaces each have their own checkbox. It is available for these patterns:

| Pattern | Global fill off | Global fill on |
|---|---|---|
| **[Monotonic line](strength_settings_patterns#monotonic-line)**<br>One sweep across the holes. | ![global_fill_monotonic_line_off](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/top-bottom-shells/global_fill_monotonic_line_off.png?raw=true) | ![global_fill_monotonic_line_on](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/top-bottom-shells/global_fill_monotonic_line_on.png?raw=true) |
| **[Rectilinear](strength_settings_patterns#rectilinear)**<br>One sweep across the holes, with the turns along the walls still joined. | ![global_fill_rectilinear_off](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/top-bottom-shells/global_fill_rectilinear_off.png?raw=true) | ![global_fill_rectilinear_on](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/top-bottom-shells/global_fill_rectilinear_on.png?raw=true) |
| **[Aligned Rectilinear](strength_settings_patterns#aligned-rectilinear)**<br>One sweep across the holes, with the turns along the walls still joined. | ![global_fill_aligned_rectilinear_off](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/top-bottom-shells/global_fill_aligned_rectilinear_off.png?raw=true) | ![global_fill_aligned_rectilinear_on](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/top-bottom-shells/global_fill_aligned_rectilinear_on.png?raw=true) |
| **[Contour Concentric](strength_settings_patterns#contour-concentric)**<br>Ring by ring, from the edge to the center. | ![global_fill_contour_concentric_off](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/top-bottom-shells/global_fill_contour_concentric_off.png?raw=true) | ![global_fill_contour_concentric_on](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/top-bottom-shells/global_fill_contour_concentric_on.png?raw=true) |
| **[Archimedean Chords](strength_settings_patterns#archimedean-chords)**<br>Along the spiral, from the center outwards. | ![global_fill_archimedean_chords_off](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/top-bottom-shells/global_fill_archimedean_chords_off.png?raw=true) | ![global_fill_archimedean_chords_on](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/top-bottom-shells/global_fill_archimedean_chords_on.png?raw=true) |
| **[Octagram Spiral](strength_settings_patterns#octagram-spiral)**<br>Along the spiral, from the center outwards. | ![global_fill_octagram_spiral_off](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/top-bottom-shells/global_fill_octagram_spiral_off.png?raw=true) | ![global_fill_octagram_spiral_on](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/top-bottom-shells/global_fill_octagram_spiral_on.png?raw=true) |

The pictures show a top surface partly printed, with the travels in blue.

With Contour Concentric, Archimedean Chords and Octagram Spiral, the **Outward** and **Inward** [Fill Orders](#fill-order) already print this way. The checkbox only shows with the **Default** order.

- Printing takes a little longer, as the nozzle travels more. The more and larger the holes, the longer it takes.
- Surfaces that don't touch each other are still filled one at a time.
- Slicing a surface with many holes takes longer with [Avoid crossing walls](quality_settings_wall_and_surfaces#avoid-crossing-walls) enabled.

> [!TIP]
> Enable [Print infill first](quality_settings_wall_and_surfaces#print-infill-first) together with global fill to avoid marks on the walls. The nozzle passes over the walls of a hole each time it travels across it, and if they are already printed, it can drag or ooze on them. With the infill first, the walls are printed after the surface.  
> The first layer always prints its walls first, so this doesn't help the bottom surface on the build plate. Printing the infill first can also affect the outer walls: see [Print infill first](quality_settings_wall_and_surfaces#print-infill-first) for how to limit it.

> [!NOTE]
> A Bambu Studio project that uses the *Global monotonic line* pattern opens as Monotonic line with global fill.
