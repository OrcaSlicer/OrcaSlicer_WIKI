# Seam

Unless printed in spiral vase mode, every layer needs to begin somewhere and end somewhere. That start and end of the extrusion is what results in what visually looks like a seam on the perimeters. This section contains options to control the visual appearance of a seam.

- [Seam Position](#seam-position)
    - [Aligned](#aligned)
    - [Aligned Back](#aligned-back)
    - [Nearest](#nearest)
    - [Back](#back)
    - [Random](#random)
- [Modifiers](#modifiers)
    - [Staggered inner seams](#staggered-inner-seams)
    - [Seam gap](#seam-gap)
    - [Scarf joint seam](#scarf-joint-seam)
        - [Scarf joint seam Type](#scarf-joint-seam-type)
        - [Conditional scarf joint](#conditional-scarf-joint)
        - [Scarf joint speed](#scarf-joint-speed)
        - [Scarf joint height](#scarf-joint-height)
        - [Scarf around entire wall](#scarf-around-entire-wall)
        - [Scarf length](#scarf-length)
        - [Scarf steps](#scarf-steps)
        - [Scarf joint flow ratio](#scarf-joint-flow-ratio)
        - [Scarf joint for inner walls](#scarf-joint-for-inner-walls)
    - [Role based wipe speed](#role-based-wipe-speed)
    - [Wipe speed](#wipe-speed)
    - [Wipe on loop (inward movement)](#wipe-on-loop-inward-movement)
    - [Wipe inward](#wipe-inward)
        - [Wipe inward distance](#wipe-inward-distance)
    - [Wipe Before External](#wipe-before-external)
    - [Retract after outer wall](#retract-after-outer-wall)
- [Tips](#tips)
- [Troubleshooting Seam Performance](#troubleshooting-seam-performance)
    - [Troubleshooting the Start of a Seam](#troubleshooting-the-start-of-a-seam)
    - [Troubleshooting the End of a Seam](#troubleshooting-the-end-of-a-seam)
    - [The Role of Wall Ordering in Seam Appearance](#the-role-of-wall-ordering-in-seam-appearance)

## Seam Position

[Mode](option_mode): `Simple`.  
[Variable](built_in_placeholders_variables): `seam_position`.  
[Type](option_type#choice): `Choice`.  
[Options](option_type#choice): `nearest, aligned, aligned_back, back, random`.  
[CLI Example](cli_mode#setting-overrides): `--seam-position=nearest`.  
Controlling the position of seams can help improve the appearance and strength of the final print.

Typically, [Aligned Back](#aligned-back), [Aligned](#aligned), or [Back](#back) work the best, especially in combination with [seam painting](prepare_seam_painting) or [Precise Seam](prepare_precise_seam) modifiers.  
However, as seams create weak points and slight surface "bulges" or "divots", [random](#random) seam placement may be optimal for parts that need higher strength as that weak point is spread to different locations between layers (e.g., a pin meant to fit through a hole).

### Aligned

Will attempt to align the seams vertically across layers, placing them at the least visible spots of the model, such as concave corners.

![seam-aligned](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/seam/seam-aligned.png?raw=true)

### Aligned Back

Combines [Aligned](#aligned) and [Back](#back) strategies by prioritizing seam placement away from the front-facing side while still finding optimal hidden locations for other orientations.  
This is particularly useful for directional models like sculptures or figurines that have a clear front view.  
Unlike "Back" which always places seams at the rearmost position, "Aligned Back" uses intelligent positioning that avoids the front while maintaining sophisticated seam hiding capabilities.

![seam-aligned-back](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/seam/seam-aligned-back.png?raw=true)

### Nearest

Picks the seam at the point that is closest to where the nozzle already is (while still preferring concave corners, avoiding overhangs, and avoiding visible spots). This reduces travel moves but results in seams scattered around the object rather than aligned in a vertical line.

![seam-nearest](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/seam/seam-nearest.png?raw=true)

### Back

This option places the seam on the back side (Max Y point in that layer) of the object, away from the view. It is useful for objects that will be displayed with a specific orientation.

![seam-back](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/seam/seam-back.png?raw=true)

### Random

This option places the seam randomly across the object, which can help to distribute the seam points and increase the overall strength of the print.

![seam-random](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/seam/seam-random.png?raw=true)

## Modifiers

### Staggered inner seams

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `staggered_inner_seams`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--staggered-inner-seams=1`.  
As the seam location forms a weak point in the print, staggering the seam on the internal perimeters can help reduce stress points. This setting shifts the seam of each internal wall along the loop, away from the external perimeter seam, by an amount based on the wall's depth, forming a zigzag pattern. This way, the internal and external seams don't all align at the same point, distributing those weak points further away from the seam location, hence making the part stronger. It can also help improve the water tightness of your model.

> [!IMPORTANT]
> NEW FEATURE: **Staggering that follows the wall order**  
> Available in: [Nightly builds](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/nightly-builds).

| Disabled | Enabled |
|---|---|
| ![seam-staggered-disabled](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/seam/seam-staggered-disabled.png?raw=true) | ![seam-staggered-inner-outer](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/seam/seam-staggered-inner-outer.png?raw=true) |

The numbers mark where each wall starts, in print order. The gray arrow is the print direction.

Each wall starts a little ahead of where the previous one ended, so the nozzle keeps going in the print direction instead of jumping back between walls. The side the inner seams move to depends on the [Walls printing order](quality_settings_wall_and_surfaces#walls-printing-order):

- **Inner/Outer**: the inner walls print before the outer wall, so their seams sit behind the outer seam.
- **Outer/Inner**: the inner walls print after the outer wall, so their seams sit ahead of it.
- **Inner/Outer/Inner**: the inner wall next to the outer one has its seam ahead of the outer seam, the deeper walls behind it.

| Inner/Outer | Outer/Inner | Inner/Outer/Inner |
|---|---|---|
| ![seam-staggered-inner-outer](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/seam/seam-staggered-inner-outer.png?raw=true) | ![seam-staggered-outer-inner](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/seam/seam-staggered-outer-inner.png?raw=true) | ![seam-staggered-inner-outer-inner](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/seam/seam-staggered-inner-outer-inner.png?raw=true) |

With [Reverse on even](quality_settings_overhangs#reverse-on-even), the inner seams of the reversed layers move to the opposite side.

If only the [internal walls are reversed](quality_settings_overhangs#reverse-internal-only), the nozzle has to turn around between the inner and outer walls of those layers. It turns on the inner walls, inside the part, so it reaches and leaves the outer wall in the direction the outer wall is printed.

| Inner/Outer | Outer/Inner | Inner/Outer/Inner |
|---|---|---|
| ![seam-staggered-reversed-inner-outer](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/seam/seam-staggered-reversed-inner-outer.png?raw=true) | ![seam-staggered-reversed-outer-inner](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/seam/seam-staggered-reversed-outer-inner.png?raw=true) | ![seam-staggered-reversed-inner-outer-inner](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/seam/seam-staggered-reversed-inner-outer-inner.png?raw=true) |

The orange arrow is the print direction of the outer wall, the yellow arrow that of the inner walls.

### Seam gap

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `seam_gap`.  
[Type](option_type#integer-float-percentage): `Float or Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--seam-gap=20%`.  
Controls the gap in mm or as a percentage of the nozzle size between the two ends of a loop starting and ending with a seam.

- A larger gap will reduce the bulging seen at the seam.
- A smaller gap reduces the visual appearance of a seam.

For a well-tuned printer with [pressure advance](pressure_advance_calib) and [filament retraction](retraction_calib), a value of **0-15%** is typically optimal.

![seam-gap](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/seam/seam-gap.gif?raw=true)

### Scarf joint seam

[Modes](option_mode):  
`Advanced` [Variables](built_in_placeholders_variables): `seam_slope_type`, `seam_slope_conditional`, `scarf_angle_threshold`, `scarf_overhang_threshold`, `scarf_joint_speed`, `seam_slope_start_height`, `seam_slope_entire_loop`, `seam_slope_min_length`, `seam_slope_steps`, `seam_slope_inner_walls`.  
`Expert` [Variable](built_in_placeholders_variables): `scarf_joint_flow_ratio`.  
Adjusts the extrusion flow rate at seam points to create a smooth overlap between the start and end of each loop, minimizing visible defects.

![scarf-joint-seam](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/seam/scarf-joint-seam.png?raw=true)

Advantages:

- Reduces visible z-seams
- Improves cosmetic quality of curved surfaces
- Can slightly improve part strength at seams by softening transitions

Disadvantages:

- May increase print time slightly
- Less effective on sharp corners and overhangs
- Requires tuning of parameters like length, speed, and flow for best results

Scarf joints are never applied on the first layer, in [spiral vase](others_settings_special_mode#spiral-vase) mode, or on [belt printers](belt_printing#features-that-are-not-available).

> [!NOTE]
> Read more here: [Better Seams - An OrcaSlicer Guide](https://www.printables.com/model/783313-better-seams-an-orca-slicer-guide-to-using-scarf-s).

#### Scarf joint seam Type

- **None:** Scarf joint seams are disabled (default).
- **Contour:** Applies scarf seams only to the outer wall of the model's contours, not to holes.
- **Contour and hole:** Applies scarf seams to the outer walls of both contours and holes.

#### Conditional scarf joint

Applies scarf joints only to smooth, curved perimeters, where a traditional seam cannot be hidden in a sharp corner. A perimeter with a corner sharper than the *Conditional angle threshold* (default 155°) keeps a standard seam, as does a seam whose overhang exceeds the *Conditional overhang threshold* (default 40% of the wall width).

#### Scarf joint speed

This option sets the printing speed for scarf joints.  
It is recommended to print scarf joints at a slow speed (less than 100 mm/s).  
It's also advisable to enable [Extrusion rate smoothing](speed_settings_advanced) if the set speed varies significantly from the speed of the outer or inner walls. If the speed specified here is higher than the speed of the outer or inner walls, the printer will default to the slower of the two speeds. When specified as a percentage (e.g., 80%), the speed is calculated based on the respective outer or inner wall speed. The default value is set to 100%.

#### Scarf joint height

Defines the vertical offset for the start of the scarf ramp, specified either in millimeters or as a percentage of the current layer height.  
A value of 0 means the scarf begins at the top of the previous layer and ramps up to the full layer height over the scarf length.  
For example, on the second layer with a 0.2 mm layer height, setting this to 50% (0.1 mm) will start the scarf at 0.3 mm and ramp up to 0.4 mm by the end of the scarf length, while the rest of the lines print at 0.4 mm.  
This setting helps create a smoother transition and can reduce visible seam artifacts.

#### Scarf around entire wall

If enabled, the scarf joint wraps around the full perimeter of the wall. Typically disabled, as this may increase print time without significant seam improvement.

#### Scarf length

Defines the horizontal length over which the scarf ramp transitions. A value of 0 disables the scarf joint. The default (20 mm) generally offers smooth and effective blending.

#### Scarf steps

Minimum number of segments used to build the scarf transition.  
More steps create a smoother gradient, but the default value (10) is sufficient in most cases.

#### Scarf joint flow ratio

Adjusts extrusion flow during scarf printing. A value of 1 applies standard flow. Lower values reduce flow but may introduce under-extrusion.  
Recommended to keep at 1.

#### Scarf joint for inner walls

When enabled, scarf joints are also applied to inner walls, not only to the outer wall. This has minimal visual impact and is usually left disabled unless inner seam quality is a priority.

### Role based wipe speed

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `role_based_wipe_speed`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--role-based-wipe-speed=1`.  
Controls the speed of a wipe motion, i.e., how fast the nozzle will move over a printed area to "clean" it before traveling to another area of the model.  
It is recommended to turn this option on, to ensure the nozzle performs the wipe motion with the same speed that the feature was printed with.

### Wipe speed

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `wipe_speed`.  
[Type](option_type#integer-float-percentage): `Float or Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--wipe-speed=20%`.  
If [Role based wipe speed](#role-based-wipe-speed) is disabled, this sets the wipe speed, either as an absolute value or as a percentage of the travel speed.

### Wipe on loop (inward movement)

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `wipe_on_loops`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--wipe-on-loops=1`.  
When finishing printing an outer wall "loop" (i.e., an extrusion that starts and ends at the same point), move the nozzle slightly inwards towards the part. This only applies when [Wall loops](strength_settings_walls#wall-loops) is greater than 1. That move aims to reduce seam unevenness by tucking in the end of the seam to the part. It also slightly cleans the nozzle before traveling to the next area of the model, reducing stringing.  
The inward move itself is a short, fixed move of about 20% of the nozzle diameter. The wipe and retraction that follow use your printer/material Wipe distance and Retract amount before wipe values.

![seam-wipe-on-loop](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/seam/seam-wipe-on-loop.png?raw=true)

![seam-wipe-on-loops-options](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/seam/seam-wipe-on-loops-options.png?raw=true)

### Wipe inward

[Mode](option_mode): `Expert`.  
[Variables](built_in_placeholders_variables): `wipe_inward`, `wipe_inward_distance`.  
[Type](option_type): `wipe_inward` (Boolean), `wipe_inward_distance` (Float or Percentage).  
[CLI Example](cli_mode#setting-overrides): `--wipe-inward=1` (`wipe_inward` shown; other variables above follow their own type).  

Shifts the wipe that follows an external wall away from the outer surface and onto the inner wall next to it. Instead of running the hot nozzle back over the outside of the part it has just extruded, the nozzle wipes over material that is no longer visible, which reduces the reheating that leaves a mark around the seam. This is most noticeable at layer heights below 0.1 mm, where wipe marks stand out the most.

It applies only to external walls, including the walls around holes. On an outer contour the wipe moves inwards; around a hole it moves outwards, away from the hole and into the surrounding material. Inner walls, infill and supports keep their regular wipe.

The inward wipe runs at the end of the external loop, after the [Wipe on loop](#wipe-on-loop-inward-movement) move if that option is enabled. Like the regular wipe, it runs only when the travel off the wall retracts and never adds a retraction by itself. With [Retract after outer wall](#retract-after-outer-wall) on, the default, that travel always retracts, so the inward wipe also runs before a short travel to the next wall.

For the option to take effect:

- [Wipe while retracting](printer_extruder_retraction#wipe-while-retracting) must be enabled for the filament in use, and the length of the move is limited by the [Wipe distance](printer_extruder_retraction#wipe-distance).
- An inner wall beside the seam must already be on the plate when the wipe runs, so the region needs more than one wall and a wall order that prints the inner walls first. With [Outer/Inner](quality_settings_wall_and_surfaces#outerinner) order the inner wall has not been printed yet, so the regular wipe is kept.

Orca keeps the regular wipe path whenever no supported inward path exists: single wall areas, places where the inner wall is locally missing, tight corners, narrow features or a wide [seam gap](#seam-gap). The fallback is silent and only affects the loops concerned. Both the classic and Arachne wall generators are supported, and the real width of each path is used, so automatic [line widths](quality_settings_line_width) and Arachne's variable widths are taken into account.

> [!NOTE]
> Inward wiping is switched off automatically during the [Pressure Advance](pressure_advance_calib) and [Retraction](retraction_calib) calibrations so that it cannot mask the behavior being measured.

#### Wipe inward distance

How far the wipe path is shifted away from the external perimeter, either in millimeters or as a percentage of the actual outer wall extrusion width. The default, 50%, shifts the path by half of the outer wall width, which places it over the boundary between the outer and the inner wall.

The offset is clamped by the actual outer wall width and by the spacing available to the adjacent wall, so values above 100%, or the equivalent absolute distance, have no further effect. Setting it to 0 disables the offset and the regular wipe is used.

This option is only shown when *Wipe inward* is enabled.

### Wipe Before External

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `wipe_before_external_loop`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--wipe-before-external-loop=1`.  
To minimize the visibility of potential over-extrusion at the start of an external perimeter, the de-retraction move is performed slightly inside the model, next to the start of the external perimeter. That way, any potential over-extrusion is hidden from the outside surface.

This is useful when printing with [Outer/Inner](quality_settings_wall_and_surfaces#outerinner) or [Inner/Outer/Inner](quality_settings_wall_and_surfaces#innerouterinner) wall print order, as in these modes it is more likely that an external perimeter is printed immediately after a de-retraction move, which would cause slight extrusion variance at the start of a seam.

### Retract after outer wall

[Mode](option_mode): `Developer`.  
[Variable](built_in_placeholders_variables): `retract_after_outer_wall`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--retract-after-outer-wall=1`.  

> [!IMPORTANT]
> NEW FEATURE: **Retract after outer wall**  
> Available in: [Nightly builds](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/nightly-builds).

Always retracts when the nozzle leaves an outer wall, even if the travel is shorter than the [Travel distance threshold](printer_extruder_retraction#travel-distance-threshold).

Without a retraction, the nozzle leaves the end of the outer wall still under pressure. When the next feature starts right next to the seam, as gap infill often does inside thin walls, the short travel drags the molten end of the wall inward. Layer after layer, this forms a dent along the seam.

The retraction is the same as after a long travel: it uses your [retraction length](printer_extruder_retraction#length), [wipe](printer_extruder_retraction#wipe-while-retracting) and [Z-hop](printer_extruder_z_hop) settings, and runs the [inward wipe](#wipe-inward) if that option is enabled. With firmware retraction it emits `G10`/`G11`; with a retraction length of 0, only the wipe is added.

Only the travel off the outer wall ignores the threshold, whether or not the wall overhangs, and including the walls around holes. Every other travel keeps it, including the short travel from an inner wall to the outer wall, so the start of the seam is not affected. [Extra perimeters on overhangs](quality_settings_overhangs#extra-perimeters-on-overhangs) do not count as an outer wall.

Lowering the Travel distance threshold also removes the dent, but adds retractions everywhere: on the roof and chimney of a 3DBenchy, lowering it from 1 mm to 0.3 mm tripled the retractions, while this option added 3%. On a full 3DBenchy it adds about 1.5–5% more retractions and about 1% more print time.

The option is on by default. To turn it off, enable [Developer mode](option_mode).

> [!NOTE]
> Retract after outer wall is switched off automatically during the [Pressure Advance](pressure_advance_calib) and [Retraction](retraction_calib) calibrations.

## Tips

With seams being inevitable when 3D printing using FFF, there are two distinct approaches on how to deal with them:

1. **Try and hide the seam as much as possible:** This can be done by enabling scarf seam, which works very well, especially with simple models with limited overhang regions.
2. **Try and make the seam as "clean" and "distinct" as possible:** This can be done by tuning the seam gap and enabling role-based wipe speed, wipe on loops, wipe inward, and wipe before the external loop.

## Troubleshooting Seam Performance

The section below will focus on troubleshooting traditional seams. For scarf seam troubleshooting, refer to the guide linked above.

There are several factors that influence how clean the seam of your model is, with the biggest one being extrusion control after a travel move. As a seam defines the start and end of an extrusion, it is critical that:

1. **The same amount of material is extruded at the same point across layers** to ensure a consistent visual appearance at the start of a seam.
2. **The printer consistently stops extruding at the same point** across layers.

However, due to mechanical and material tolerances, as well as the very nature of 3D printing with FFF, that is not always possible. Hopefully with some tuning you'll be able to achieve prints like this!

![seam-quality](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/seam/seam-quality.jpg?raw=true)

### Troubleshooting the Start of a Seam

Imagine the scenario where the toolhead finishes printing a layer line on one side of the bed, retracts, travels the whole distance of the bed to de-retract, and starts printing another part. Compare this to the scenario where the toolhead finishes printing an internal perimeter and only travels a few mm to start printing an external perimeter, without even retracting or de-retracting.

The first scenario has much more opportunity for the filament to ooze outside the nozzle, resulting in a small blob forming at the start of the seam or, conversely, if too much material has leaked, a gap/under-extrusion at the start of the seam.

The key to a consistent start of a seam is to reduce the opportunity for ooze as much as possible. The good news is that this is mostly tunable by:

1. **Ensure your pressure advance is calibrated correctly**. A too low pressure advance will result in the nozzle experiencing excess pressure at the end of the previous extrusion, which increases the chance of oozing when traveling.
2. **Make sure your travel speed is as fast as possible within your printer's limits**, and the travel acceleration is as high as practically possible, again within the printer's limits. This reduces the travel time between features, reducing oozing.
3. **Enable Wipe before external loop** – this setting performs the de-retraction move inside the model, hence reducing the visual appearance of the "blob" if it does appear at the seam.
4. **Increase your travel distance threshold to be such that small travel moves do not trigger a retraction and de-retraction operation**, reducing extrusion variances caused by the extruder tolerances. 2-4mm is a good starting point as, if your PA is tuned correctly and your travel speed and acceleration are high, it is unlikely that the nozzle will ooze in the milliseconds it will take to travel to the new location.
5. **Enable retract on layer change**, to ensure the start of your layer is always performed under the same conditions – a de-pressurized nozzle with retracted filament.

In addition, some toolhead systems are inherently better at seams compared to others. For example, high-flow nozzles with larger melt zones usually have poorer extrusion control as more of the material is in a molten state inside the nozzle. They tend to string more, ooze easier, and hence have poorer seam performance. Conversely, smaller melt zone nozzles have more of the filament solid in their heat zone, leading to more accurate extrusion control and better seam performance.

So this is a trade-off between print speed and print quality. From experimental data, volcano-type nozzles tend to perform the worst at seams, followed by CHT-type nozzles, and finally regular flow nozzles.

In addition, larger nozzle diameters allow for more opportunity for material to leak compared to smaller diameter nozzles. A 0.2/0.25 mm nozzle will have significantly better seam performance than a 0.4, and that will have much better performance than a 0.6mm nozzle and so forth.

### Troubleshooting the End of a Seam

The end of a seam is much easier to get right, as the extrusion system is already at a pressure equilibrium while printing. It just needs to stop extruding at the right time and consistently.

**If you are getting bulges at the seam**, the extruder is not stopping at the right time. The first thing to tune would be **pressure advance** – too low of a PA will result in the nozzle still being pressurized when finishing the print move, hence leaving a wider line at the end as it stops printing.

And the opposite is true too – **too high PA will result in under extrusion at the end of a print move**, shown as a larger-than-needed gap at the seam. Thankfully, tuning PA is straightforward, so run the calibration tests and pick the optimal value for your material, print speed, and acceleration.

Furthermore, the printer mechanics have tolerances – the print head may be requested to stop at point XY but practically it cannot stop precisely at that point due to the limits of micro-stepping, belt tension, and toolhead rigidity. Here is where tuning the seam gap comes into effect. **A slightly larger seam gap will allow for more variance to be tolerated at the end of a print move before showing as a seam bulge**. Experiment with this value after you are certain your PA is tuned correctly and your travel speeds and retractions are set appropriately.

Finally, the techniques of **wiping can help improve the visual continuity and consistency of a seam** (please note, these settings do not make the seam less visible, but rather make them more consistent!). Wiping on loops with a consistent speed helps tuck in the end of the seam, hiding the effects of retraction from view.

### The Role of Wall Ordering in Seam Appearance

The order of wall printing plays a significant role in the appearance of a seam. **Starting to print the external perimeter first after a long travel move will always result in more visible artifacts compared to printing the internal perimeters first and traveling just a few mm to print the external perimeter.**

For optimal seam performance, printing with **inner-outer-inner wall order is typically best, followed by inner-outer**. It reduces the amount of traveling performed prior to printing the external perimeter and keeps the nozzle pressure as consistent as possible, compared to printing outer-inner.
