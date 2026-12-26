# Line Width

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `line_width`.  
[Type](option_type#integer-float-percentage): `Float or Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--line-width=20%`.  
These settings define how wide each extruded line of filament will be.  
Line width can be configured in two ways:

- Fixed value in millimeters (mm)
- Percentage of the nozzle diameter

> [!TIP]
> Using percentages allows the slicer to automatically adjust the line width when the nozzle size changes, helping maintain consistent print quality across different nozzle sizes.

A good starting point is setting the line width to **100% of the nozzle diameter**. Values below this may lead to poor adhesion, while values above **150%** can cause **over-extrusion**, resulting in blobs or poor surface quality.  
However, slightly wider lines generally improve **layer bonding** and **print strength**, especially for internal features like walls and infill.

> [!NOTE]
> **Line width is the width of the line as laid on the layer.** Orca calculates the extruded volume from the line width and layer height, so a 100% line width gives a line as wide as the nozzle, and higher values squish the line wider than the nozzle opening.  
> You can read more on the flow math here: [Flow Math](https://manual.slic3r.org/advanced/flow-math).

> [!IMPORTANT]
> This will match only if using the [**Classic** wall generator](quality_settings_wall_generator#classic).  
> [**Arachne**](quality_settings_wall_generator#arachne) and [**Argentum**](quality_settings_wall_generator#argentum) will adjust the line width dynamically based on the model's geometry, using these values as a reference.

## Line Types

In OrcaSlicer, you can assign different line widths to specific parts of the print. Each type can be customized:

### Default

Fallback value used when a specific line width is not set (set to `0`).

### First Layer

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `initial_layer_line_width`.  
[Type](option_type#integer-float-percentage): `Float or Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--initial-layer-line-width=20%`.  
A wider first layer (with a higher [first layer height](quality_settings_layer_height#first-layer-height)) improves bed adhesion and compensates for uneven build surfaces.  
First layer line width also overrides [Brim's](others_settings_brim) and [Skirt's](others_settings_skirt) line width.

### Outer Wall

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `outer_wall_line_width`.  
[Type](option_type#integer-float-percentage): `Float or Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--outer-wall-line-width=20%`.  
Controls dimensional accuracy and surface finish.  
Recommended: **105%–120%** of the nozzle diameter for clean overhangs and detail.

### Inner Wall

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `inner_wall_line_width`.  
[Type](option_type#integer-float-percentage): `Float or Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--inner-wall-line-width=20%`.  
Can be set wider than the outer wall to enhance structural strength.  
Typical value: **≥120%**.

### Top Surface

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `top_surface_line_width`.  
[Type](option_type#integer-float-percentage): `Float or Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--top-surface-line-width=20%`.  
Affects the quality of visible top layers.  
Recommended: **100%–105%** for smooth results without over-extrusion.

### Sparse Infill

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `sparse_infill_line_width`.  
[Type](option_type#integer-float-percentage): `Float or Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--sparse-infill-line-width=20%`.  
Recommended to use a conservative value, typically around 115% to improve layer adhesion without getting near volumetric flow limitations.  
If you need stronger infill, it's recommended to use [infill line multiplier](strength_settings_infill#fill-multiline) when possible.

### Internal Solid Infill

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `internal_solid_infill_line_width`.  
[Type](option_type#integer-float-percentage): `Float or Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--internal-solid-infill-line-width=20%`.  
Used for internal solid infill, bottom surfaces, and [100% infill](strength_settings_infill#sparse-infill-density).  
Recommended: **~110%** for good layer adhesion and visual quality.

### Support

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `support_line_width`.  
[Type](option_type#integer-float-percentage): `Float or Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--support-line-width=20%`.  
Typically set to **100%** to balance material usage and functionality. Reducing it too much can lead to weak support structures that may not hold up during printing or break easily during removal, leaving debris on the model.

### Bridge

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `bridge_line_width`.  
[Type](option_type#integer-float-percentage): `Float or Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--bridge-line-width=20%`.  
Bridges are printed in mid-air, so the bridge line width can't exceed the nozzle diameter.  
To make adjacent bridge lines bond properly and reduce sagging, it's recommended to use **~100%** of the nozzle diameter and increase [Bridge density](quality_settings_bridging#bridge-density).

![bridge_line_width_1](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/bridging/bridge_line_width_1.svg?raw=true)
![bridge_line_width_2](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/bridging/bridge_line_width_2.svg?raw=true)

> [!TIP]
> If disabled (set to 0), [Internal Solid Infill](#internal-solid-infill) line width will be used for bridges (thick bridges use the nozzle diameter instead).  
> This allows you to use a theoretically wider line width for bridges.  
> However, it is recommended to use [thick bridges](quality_settings_bridging#thick-bridges) or a [bridge flow adjustment](quality_settings_bridging#flow-ratio) instead.
