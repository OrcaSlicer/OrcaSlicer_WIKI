# Prime Tower

[Mode](option_mode): `Simple`.  
[Variable](built_in_placeholders_variables): `enable_prime_tower`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--enable-prime-tower=1`.  
The prime tower is a sacrificial structure printed next to the objects. After every filament change the nozzle first prints on the tower, so the leftovers of the previous filament and any ooze end up there, and the flow is stable again when the nozzle returns to the object.

![prime-tower-print](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-print.png?raw=true)

*A plate with three filaments and its prime tower.*

The tower is printed when this option is enabled and the plate uses more than one filament. [Smooth timelapse](others_settings_special_mode#timelapse) and [clumping detection](others_settings_special_mode#enable-clumping-detection) also print it with a single filament. It grows together with the objects: a layer without a filament change gets a mostly hollow *sparse* layer, so the tower is ready for the next change. To print fewer of them, see [No sparse layers](#no-sparse-layers) and [Combine sparse layers](#combine-sparse-layers).

> [!TIP]
> To use less filament, purge into the print instead with the [Flush options](multimaterial_settings_flush_options).

> [!NOTE]
> There are two kinds of tower, and some settings on this page only work with one of them. The printer's [Wipe tower type](printer_multimaterial_wipe_tower) selects it. Bambu Lab printers always use the Type 1 tower. [Wipe Tower Rotation Angle](#wipe-tower-rotation-angle), [Maximal bridging distance](#maximal-bridging-distance), [Wipe tower purge lines spacing](#wipe-tower-purge-lines-spacing), [Extra flow for purge](#extra-flow-for-purge), [Maximum wipe tower print speed](#maximum-wipe-tower-print-speed) and [Stabilization cone apex angle](#stabilization-cone-apex-angle) are only shown with the Type 2 tower.

- [Size and position](#size-and-position)
- [Skip points](#skip-points)
- [Enable tower interface features](#enable-tower-interface-features)
    - [Cool down from interface boost during prime tower](#cool-down-from-interface-boost-during-prime-tower)
- [Internal ribs](#internal-ribs)
- [Width](#width)
- [Prime volume](#prime-volume)
- [Brim width](#brim-width)
- [Infill gap](#infill-gap)
- [Wipe Tower Rotation Angle](#wipe-tower-rotation-angle)
- [Maximal bridging distance](#maximal-bridging-distance)
- [Wipe tower purge lines spacing](#wipe-tower-purge-lines-spacing)
- [Extra flow for purge](#extra-flow-for-purge)
- [Maximum wipe tower print speed](#maximum-wipe-tower-print-speed)
- [Wall type](#wall-type)
    - [Rectangle](#rectangle)
    - [Cone](#cone)
        - [Stabilization cone apex angle](#stabilization-cone-apex-angle)
    - [Rib](#rib)
        - [Extra rib length](#extra-rib-length)
        - [Rib width](#rib-width)
        - [Fillet wall](#fillet-wall)
- [No sparse layers](#no-sparse-layers)
- [Combine sparse layers](#combine-sparse-layers)
- [Prime all printing extruders](#prime-all-printing-extruders)
- [Belt purge tower width](#belt-purge-tower-width)

## Size and position

[Width](#width) sets one side of the tower, except with the [Rib](#rib) wall, which makes it square. OrcaSlicer calculates the depth so that the layer with the most purging fits. The tower gets larger with:

- **More filaments** on the plate, or larger purge volumes.
- **Thinner layers**, because every filament change purges the same volume whatever the layer height. A [variable layer height](prepare_variable_layer_height) or a height range counts with its thinnest layer.
- **[Cyclic](multimaterial_settings_advanced#toolchange-ordering) toolchange ordering**, because each layer also changes back to the first filament.
- **[Filament ramming](printer_multimaterial_wipe_tower#enable-filament-ramming)** with the Type 2 tower, because the ramming is printed on the tower too.
- **More height**, because a tall tower needs a minimum depth to stay stable: about 5 mm for a 5 mm tall tower, 20 mm at 100 mm, 40 mm at 250 mm and 60 mm from 350 mm. The [Rib](#rib) wall makes its ribs longer instead.

These towers have the same width and purge the same volume, with three layer heights:

| 0.1 mm layers | 0.2 mm layers | 0.3 mm layers |
|:---:|:---:|:---:|
| ![prime-tower-layer-height-01](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-layer-height-01.png?raw=true) | ![prime-tower-layer-height-02](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-layer-height-02.png?raw=true) | ![prime-tower-layer-height-03](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-layer-height-03.png?raw=true) |

Here the plate uses three filaments. Cyclic ordering adds one more filament change to the layer:

| Default ordering | Cyclic ordering |
|:---:|:---:|
| ![prime-tower-order-default](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-order-default.png?raw=true) | ![prime-tower-order-cyclic](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-order-cyclic.png?raw=true) |

### Placing the tower

Drag the tower in **Prepare** to move it, like any object. Its colored sections show the filaments on the plate.

![prime-tower-prepare](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-prepare.png?raw=true)

The tower shown in **Prepare** is an estimate, and its exact size is only known after slicing. If the sliced tower doesn't fit where you placed it, OrcaSlicer moves it to the nearest free spot and shows a notification. If there is no free spot, slicing stops with an error such as "Prime tower is partially outside the printable area, and it cannot be printed." In that case, free some space on the plate, use thicker layers, or reduce the purge volumes.

> [!IMPORTANT]
> NEW FEATURE: **The tower is moved when it doesn't fit**  
> Available in: [Nightly builds](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/nightly-builds).
> Stable releases don't move the tower while slicing. They stop with the error above, and can show the tower smaller than it prints.

## Skip points

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `prime_tower_skip_points`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--prime-tower-skip-points=1`.  

Leaves a short gap in the outer wall of the prime tower where each tool change starts its purge, so the nozzle enters the tower through the gap instead of crossing the printed wall. Enabled by default. It has no effect on the [Cone](#cone) wall of the Type 2 tower.

| Off | On |
|:---:|:---:|
| ![prime-tower-skip-points-off](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-skip-points-off.png?raw=true) | ![prime-tower-skip-points-on](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-skip-points-on.png?raw=true) |

## Enable tower interface features

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `enable_tower_interface_features`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--enable-tower-interface-features=1`.  
Changes how the prime tower is printed on interface layers, where different materials meet. On these layers the nozzle is heated to the filament's **Interface layer print temperature** (its maximum recommended nozzle temperature when set to -1), and extra filament can be pre-extruded before the purge. These values are set per filament in [Multimaterial Wipe Tower Parameters](material_multimaterial#multimaterial-wipe-tower-parameters).

The Type 1 tower applies this on the layers where a material category starts or stops being printed on the tower. The Type 2 tower applies it on every layer with a filament change, and also adds the filament's **Interface layer purge length** to the purge.

### Cool down from interface boost during prime tower

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `enable_tower_interface_cooldown_during_tower`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--enable-tower-interface-cooldown-during-tower=1`.  
Only shown when [Enable tower interface features](#enable-tower-interface-features) is enabled, and only used by the Type 2 tower. After heating to the interface temperature, the nozzle is set back to its print temperature at the start of the purge, so it cools down while the tower is printed. When disabled, the print temperature is restored only after the purge is finished.

## Internal ribs

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `prime_tower_enable_framework`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--prime-tower-enable-framework=1`.  
Adds internal ribs to increase the stability of the prime tower. Only used by the Type 1 tower, where each purge section of the tower keeps its full size up to the top instead of shrinking on upper layers that need less purging. The tower uses more filament in exchange. Disabled by default.

| Off | On |
|:---:|:---:|
| ![prime-tower-internal-ribs-off](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-internal-ribs-off.png?raw=true) | ![prime-tower-internal-ribs-on](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-internal-ribs-on.png?raw=true) |

## Width

[Mode](option_mode): `Simple`.  
[Variable](built_in_placeholders_variables): `prime_tower_width`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--prime-tower-width=1`.  
Width of the prime tower along the X axis, before [rotation](#wipe-tower-rotation-angle). Default is 60 mm. OrcaSlicer calculates the depth from the purge volume, so a narrower tower is deeper and a wider one is shallower. A tower that is much longer in one direction than in the other is easier to knock over.

It is not available with the [Rib](#rib) wall, which always makes a square tower.

## Prime volume

[Mode](option_mode): `Simple`.  
[Variable](built_in_placeholders_variables): `prime_volume`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--prime-volume=1`.  
Volume of material, in mm³, printed on the prime tower after each tool change to prime the new extruder. Default is 45 mm³.

Unless the printer is a single extruder multi-material printer with [Purge in prime tower](printer_multimaterial_wipe_tower#purge-in-prime-tower) enabled, the Type 2 tower purges this fixed volume at each tool change instead of the flushing volumes. On such printers the tower purges the flushing volumes and this option is hidden. The Type 1 tower takes the prime volume from each filament profile and uses this value only as a fallback.

## Brim width

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `prime_tower_brim_width`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--prime-tower-brim-width=1`.  
Width of the brim around the prime tower, in mm. Default is 3 mm. The brim holds the tower on the bed, so use a wider one for tall towers and for materials that warp. Set it to `Auto` (-1) to calculate it from the tower height, for example 4 mm for a 50 mm tall tower. It reaches its maximum of 8 mm at a height of 100 mm.

| 0 mm | 3 mm | 8 mm |
|:---:|:---:|:---:|
| ![prime-tower-brim-0](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-brim-0.png?raw=true) | ![prime-tower-brim-3](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-brim-3.png?raw=true) | ![prime-tower-brim-8](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-brim-8.png?raw=true) |

## Infill gap

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `prime_tower_infill_gap`.  
[Type](option_type#integer-float-percentage): `Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--prime-tower-infill-gap=20%`.  
Spacing of the purge lines on the Type 1 prime tower, as a percentage of the line width. At 100% the lines are placed right next to each other; higher values leave gaps between them and make the tower larger for the same purge volume. Default is 150%.

| 100% | 150% | 200% |
|:---:|:---:|:---:|
| ![prime-tower-infill-gap-100](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-infill-gap-100.png?raw=true) | ![prime-tower-infill-gap-150](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-infill-gap-150.png?raw=true) | ![prime-tower-infill-gap-200](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-infill-gap-200.png?raw=true) |

The Type 2 tower ignores it and uses [Wipe tower purge lines spacing](#wipe-tower-purge-lines-spacing) instead.

## Wipe Tower Rotation Angle

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `wipe_tower_rotation_angle`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--wipe-tower-rotation-angle=1`.  
Rotates the tower counterclockwise around its corner, in degrees from the X axis. Default is 0. Use it to fit the tower into the free space of the plate.

## Maximal bridging distance

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `wipe_tower_bridging`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--wipe-tower-bridging=1`.  
Maximum distance, in mm, between the cross lines inside a sparse layer of the tower. Default is 10 mm. The purge lines above bridge from one cross line to the next. Lower values support them better. Higher values use less filament and print faster, but the lines can sag and make the tower uneven.

A sparse layer of a 60 mm wide tower, seen from above:

| 5 mm | 10 mm | 20 mm |
|:---:|:---:|:---:|
| ![prime-tower-bridging-5](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-bridging-5.png?raw=true) | ![prime-tower-bridging-10](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-bridging-10.png?raw=true) | ![prime-tower-bridging-20](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-bridging-20.png?raw=true) |

## Wipe tower purge lines spacing

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `wipe_tower_extra_spacing`.  
[Type](option_type#integer-float-percentage): `Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--wipe-tower-extra-spacing=20%`.  
Spacing of the purge lines on the Type 2 tower, as a percentage of the normal spacing, from 100% to 300%. Default is 100%, which places the lines right next to each other. Higher values leave gaps between them, which makes the tower deeper for the same purge volume.

The Type 1 tower uses [Infill gap](#infill-gap) instead.

| 100% | 150% | 200% |
|:---:|:---:|:---:|
| ![prime-tower-purge-spacing-100](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-purge-spacing-100.png?raw=true) | ![prime-tower-purge-spacing-150](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-purge-spacing-150.png?raw=true) | ![prime-tower-purge-spacing-200](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-purge-spacing-200.png?raw=true) |

## Extra flow for purge

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `wipe_tower_extra_flow`.  
[Type](option_type#integer-float-percentage): `Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--wipe-tower-extra-flow=20%`.  
Flow of the purge lines on the Type 2 tower, from 100% to 300%. Default is 100%. Higher values print fewer, thicker lines. The spacing is adjusted automatically, so the purged volume and the size of the tower stay about the same.

| 100% | 150% | 200% |
|:---:|:---:|:---:|
| ![prime-tower-extra-flow-100](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-extra-flow-100.png?raw=true) | ![prime-tower-extra-flow-150](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-extra-flow-150.png?raw=true) | ![prime-tower-extra-flow-200](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-extra-flow-200.png?raw=true) |

## Maximum wipe tower print speed

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `wipe_tower_max_purge_speed`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--wipe-tower-max-purge-speed=1`.  
The maximum print speed when purging in the wipe tower and printing the wipe tower sparse layers. When purging, if the sparse infill speed or calculated speed from the filament max volumetric speed is lower, the lowest will be used instead.  
When printing the sparse layers, if the sparse infill speed or calculated speed from the filament max volumetric speed is lower, the lowest will be used instead.  
Increasing this speed may affect the tower's stability as well as increase the force with which the nozzle collides with any blobs that may have formed on the wipe tower.  
Before increasing this parameter beyond the default of 90 mm/s, make sure your printer can reliably bridge at the increased speeds and that ooze when tool changing is well controlled.  
The wipe tower external perimeters use the inner wall speed, also limited by this setting.

## Wall type

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `wipe_tower_wall_type`.  
[Type](option_type#choice): `Choice`.  
[Options](option_type#choice): `rectangle, cone, rib`.  
[CLI Example](cli_mode#setting-overrides): `--wipe-tower-wall-type=rectangle`.  
Shape of the outer wall of the tower. Default is [Rib](#rib). The cone and the ribs widen the base, so a tall tower is harder to knock over.

| Rectangle | Cone | Rib |
|:---:|:---:|:---:|
| ![prime-tower-wall-rectangle](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-wall-rectangle.png?raw=true) | ![prime-tower-wall-cone](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-wall-cone.png?raw=true) | ![prime-tower-wall-rib](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-wall-rib.png?raw=true) |

### Rectangle

A plain box with straight walls. It takes the least space on the bed, but it relies on its [brim](#brim-width) to stay upright. [Width](#width) sets one side, and the depth is calculated.

### Cone

A cone with a fillet at the bottom to help stabilize the wipe tower. Only the Type 2 tower builds the cone. The Type 1 tower prints a rectangle instead, and on Bambu Lab printers Orca switches this option back to Rectangle.

#### Stabilization cone apex angle

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `wipe_tower_cone_angle`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--wipe-tower-cone-angle=1`.  
Angle at the tip of the cone, from 0° to 90°. Default is 30°. A larger angle means a wider base. The cone is as tall as the tower, so a taller tower also gets a wider base. On a short tower the cone can be narrower than the tower itself, and then only the rectangle is visible.

| 15° | 30° | 45° |
|:---:|:---:|:---:|
| ![prime-tower-cone-15](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-cone-15.png?raw=true) | ![prime-tower-cone-30](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-cone-30.png?raw=true) | ![prime-tower-cone-45](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-cone-45.png?raw=true) |

### Rib

The default wall type. Adds a rib at each of the four corners. The ribs are longest at the base and get shorter towards the top, so the tower is stable without using much more filament. The tower is always square, so [Width](#width) cannot be set.

#### Extra rib length

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `wipe_tower_extra_rib_length`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--wipe-tower-extra-rib-length=1`.  
Length added to the ribs, in mm, up to 300 mm. Default is 0. Positive values make the base larger and the tower more stable. Negative values make the ribs shorter, but never shorter than the tower needs to hold the purge volume.

| 0 mm | 10 mm |
|:---:|:---:|
| ![prime-tower-extra-rib-length-0](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-extra-rib-length-0.png?raw=true) | ![prime-tower-extra-rib-length-10](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-extra-rib-length-10.png?raw=true) |

#### Rib width

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `wipe_tower_rib_width`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--wipe-tower-rib-width=1`.  
Width of each rib, in mm. Default is 8 mm. Wider ribs are stiffer. The ribs are never wider than half of the tower's shorter side, so a higher value has no effect on a small tower.

| 4 mm | 8 mm |
|:---:|:---:|
| ![prime-tower-rib-width-4](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-rib-width-4.png?raw=true) | ![prime-tower-rib-width-8](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-rib-width-8.png?raw=true) |

#### Fillet wall

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `wipe_tower_fillet_wall`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--wipe-tower-fillet-wall=1`.  
Rounds the corners of the rib wall, so the nozzle follows it more smoothly. Enabled by default.

| Off | On |
|:---:|:---:|
| ![prime-tower-fillet-off](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-fillet-off.png?raw=true) | ![prime-tower-fillet-on](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-fillet-on.png?raw=true) |

## No sparse layers

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `wipe_tower_no_sparse_layers`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--wipe-tower-no-sparse-layers=1`.  

If enabled, the prime tower is not printed on layers with no tool changes. The tower therefore stays low while the model keeps rising, and on the next layer that does have a tool change the extruder travels back down to print it.

This print has a filament change every 8 mm. The tower is the smaller block on the right:

| Off | On |
|:---:|:---:|
| ![prime-tower-sparse-normal](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-sparse-normal.png?raw=true) | ![prime-tower-sparse-none](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-sparse-none.png?raw=true) |

Because the tower ends up below the model, the toolhead has to reach down to it past everything already printed. Orca checks the plate for that before slicing and rejects layouts where the nozzle, the toolhead body or the gantry rod would hit an object, highlighting the collision area and the height limit it would exceed. Move the model further from the tower, lower its height, or turn this option off.

Each tower layer takes on the height of the sparse layers skipped below it, so the tower falls behind the model more slowly. It never grows past the maximum layer height of the nozzles purging on it (see [Extruder Layer Height Limits](printer_extruder_basic_information#extruder-layer-height-limits)), or three quarters of the nozzle diameter when that limit is set to 0. Two filament changes close together share the height between them, so neither purges on a sliver of a layer, and the tower never rises above the model. The tower's first layer keeps its own height.

Since the tower no longer follows the model's layers, support keeps its [Independent support layer height](support_settings_advanced#independent-support-layer-height), which any other prime tower turns off. Support layers that need no filament change are skipped like any other sparse layer, and the next change takes their height on. This needs the [Wipe Tower](multimaterial_settings_filament_for_features#wipe-tower) filament left on `Default`: a filament of its own is loaded on every layer, so no layer would be skipped.

> [!TIP]
> If the plate layout can't avoid a collision, [Combine sparse layers](#combine-sparse-layers) also cuts the time spent on sparse tower layers while keeping the tower level with the model.

> [!NOTE]
> This option has no effect when [smooth timelapse](others_settings_special_mode#timelapse) or [clumping detection](others_settings_special_mode#enable-clumping-detection) is enabled, because both keep every sparse layer of the tower. Enabling it while smooth timelapse is selected switches timelapse to traditional, and selecting smooth timelapse turns this option off.

## Combine sparse layers

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `wipe_tower_sparse_layers_combination`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--wipe-tower-sparse-layers-combination=1`.  

If enabled, consecutive layers on which the prime tower has no filament change (sparse layers) are printed as a single thicker tower layer instead of one thin layer each, the same way [Infill Combination](strength_settings_advanced#infill-combination) merges sparse infill. The merged layer is printed on the last layer of the run, at the combined height of all the layers it covers, and the layers below it skip the tower entirely.

This removes most of the travel moves to the tower on sparse layers, which shortens print time. It saves less than [No sparse layers](#no-sparse-layers), but the tower keeps rising with the model, so the toolhead never has to reach down to it: there is no collision risk and no restriction on the plate layout.

Layers are merged following these rules:

- Only whole layers are merged, so a merged layer always ends at an object layer height.
- The merged height never exceeds the maximum layer height of the nozzle printing the tower (see [Extruder Layer Height Limits](printer_extruder_basic_information#extruder-layer-height-limits)), or three quarters of the nozzle diameter when that limit is set to 0.
- Layers with a filament change are never merged, so every purge is still printed at its own height.
- The first layer is never merged.

The side of a tower with 0.15 mm layers, seen up close. The color shows where the filament changes:

| Off | On |
|:---:|:---:|
| ![prime-tower-layers-normal](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-layers-normal.png?raw=true) | ![prime-tower-layers-combined](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/prime-tower/prime-tower-layers-combined.png?raw=true) |

> [!TIP]
> At least two layers have to fit under the maximum layer height before anything is merged, so this option has no effect at common layer heights. For example, with a 0.3 mm maximum layer height, 0.2 mm layers are not merged (2 × 0.2 mm = 0.4 mm), while 0.1 mm layers are merged three at a time (3 × 0.1 mm = 0.3 mm). Use a lower layer height or raise the extruder's maximum layer height to benefit from it.

> [!NOTE]
> This option is only shown when [No sparse layers](#no-sparse-layers) is disabled, since dropping the sparse layers leaves nothing to combine. It also has no effect when [smooth timelapse](others_settings_special_mode#timelapse) or [clumping detection](others_settings_special_mode#enable-clumping-detection) is enabled, because both keep every sparse layer of the tower.

## Prime all printing extruders

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `single_extruder_multi_material_priming`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--single-extruder-multi-material-priming=1`.  
If enabled, all extruders used in the print are primed at the start of the print, before the first layer, by printing a short purge area for each of them side by side along the front edge of the bed. Only shown for printers using the Type 2 tower, and hidden when [Single Extruder Multi Material](printer_multimaterial_setup#single-extruder-multi-material) is enabled.

With Marlin firmware, the printer beeps and pauses after priming: if the print overlaps the priming area, it waits for you to remove the priming extrusions, otherwise it continues after 10 seconds. With other firmware, Orca warns when the print is too close to the priming area.

## Belt purge tower width

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `belt_purge_tower_width`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--belt-purge-tower-width=1`.  

Sets the width of the [belt purge tower](printer_multimaterial_wipe_tower#belt-purge-tower), measured across the belt. This tower replaces the prime tower on belt printers. The setting is shown when the belt purge tower is enabled in the printer settings.

Only the width is set here. The length follows the printed parts along the belt, and the height is calculated from the maximum purge volume required in a single layer. Increasing the width therefore reduces the tower's height.
