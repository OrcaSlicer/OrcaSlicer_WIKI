# Strength Advanced

- [Align directions to model](#align-directions-to-model)
- [Bridge infill direction](#bridge-infill-direction)
- [Relative Bridge Angle](#relative-bridge-angle)
- [Minimum sparse infill threshold](#minimum-sparse-infill-threshold)
- [Infill Combination](#infill-combination)
    - [Max layer height](#max-layer-height)
- [Detect narrow internal solid infill](#detect-narrow-internal-solid-infill)
- [Ensure vertical shell thickness](#ensure-vertical-shell-thickness)

## Align directions to model

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `align_infill_direction_to_model`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--align-infill-direction-to-model=1`.  
Aligns [infill](strength_settings_infill#direction), [bridge](#bridge-infill-direction), [ironing](quality_settings_ironing#angle-offset) and [top/bottom surface fill](strength_settings_top_bottom_shells#surface-pattern) directions to follow the model's orientation on the build plate.  
When enabled, these directions rotate together with the model so the printed features keep their intended orientation relative to the part, preserving optimal strength and surface characteristics regardless of how the model is placed.

![fill-direction-to-model](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/fill-direction-to-model.png?raw=true)

## Bridge infill direction

[Mode](option_mode): `Advanced`.  
[Variables](built_in_placeholders_variables): `bridge_angle`, `internal_bridge_angle`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--bridge-angle=1` (same pattern for the other variables above).  
If left to zero, the bridging angle will be calculated automatically for each specific bridge.  
Otherwise the provided angle will be used according to:

- The absolute coordinates
- The absolute coordinates + Model rotation: If [Align directions to model](#align-directions-to-model) is enabled
- The optimal automatic angle + this value: If [Relative Bridge Angle](#relative-bridge-angle) is enabled

Only the Rectilinear and One-way Rectilinear [bridge patterns](quality_settings_bridging#bridge-pattern) of external bridges use this angle. The loops and waves of the others ignore it.

> [!NOTE]
> Use 180° for zero absolute angle.

## Relative Bridge Angle

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `relative_bridge_angle`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--relative-bridge-angle=1`.  
When enabled, the bridge angle values are added to the automatically calculated bridge direction instead of overriding it.  
A small angle (<10°) is recommended to improve bridge coverage in closed shapes.

![bridge-angle-0](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/bridging/bridge-angle-0.png?raw=true)
![bridge-angle-2](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/bridging/bridge-angle-2.png?raw=true)
![bridge-angle-8](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/bridging/bridge-angle-8.png?raw=true)

## Minimum sparse infill threshold

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `minimum_sparse_infill_area`.  
[Type](option_type#integer-float-percentage): `Float`.  
[CLI Example](cli_mode#setting-overrides): `--minimum-sparse-infill-area=1`.  
Sparse infill areas smaller than the threshold value (in mm²) are replaced by [internal solid infill](strength_settings_infill#internal-solid-infill).
This setting helps to ensure that small areas of sparse infill do not compromise the strength of the print. It is particularly useful for models with intricate designs or small features where sparse infill may not provide sufficient support.

## Infill Combination

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `infill_combination`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--infill-combination=1`.  
Automatically combine [sparse infill](strength_settings_infill) of several layers so they print together, reducing print time. Walls are still printed with the original [layer height](quality_settings_layer_height).

![fill-combination](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/fill-combination.png?raw=true)

### Max layer height

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `infill_combination_max_layer_height`.  
[Type](option_type#integer-float-percentage): `Float or Percentage`.  
[CLI Example](cli_mode#setting-overrides): `--infill-combination-max-layer-height=20%`.  
Maximum layer height for the combined sparse infill.  
Set it to 0 or 100% to use the nozzle diameter (for maximum reduction in print time), or to a value of ~80% to maximize sparse infill strength.

The number of layers over which infill is combined is derived by dividing this value by the layer height and rounding down to a whole number.

Use either absolute mm values (e.g., 0.32mm for a 0.4mm nozzle) or percentages (e.g., 80%). This value must not be larger than the nozzle diameter.

## Detect narrow internal solid infill

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `detect_narrow_internal_solid_infill`.  
[Type](option_type#boolean): `Boolean`.  
[CLI Example](cli_mode#setting-overrides): `--detect-narrow-internal-solid-infill=1`.  
This option auto-detects narrow internal solid infill areas. If enabled, the [concentric pattern](strength_settings_patterns#concentric) will be used in those areas to speed up printing. Otherwise, they use the selected [internal solid infill](strength_settings_infill#internal-solid-infill) pattern (for example, the [rectilinear pattern](strength_settings_patterns#rectilinear)).

## Ensure vertical shell thickness

[Mode](option_mode): `Advanced`.  
[Variable](built_in_placeholders_variables): `ensure_vertical_shell_thickness`.  
[Type](option_type#choice): `Choice`.  
[Options](option_type#choice): `none, ensure_critical_only, ensure_moderate, ensure_all`.  
[CLI Example](cli_mode#setting-overrides): `--ensure-vertical-shell-thickness=none`.  
Add solid infill near sloping surfaces to guarantee the vertical shell thickness (top and bottom solid layers).

- **None**: No solid infill will be added anywhere. **Caution:** Use this option carefully if your model has sloped surfaces.
- **Critical Only**: Avoid adding solid infill for walls.
- **Moderate**: Add solid infill for heavily sloping surfaces only.
- **All (default)**: Add solid infill for all suitable sloping surfaces.
