# Pauses, Custom G-code and Filament Changes

In the Preview you can add a pause, a custom G-code or a filament change at an exact place of the print. For example, pause to insert a magnet or a nut, or change the filament at a given height to print a text in another color.

- [Add a code](#add-a-code)
- [Before a layer](#before-a-layer)
- [Inside a layer](#inside-a-layer)
- [Edit or delete a code](#edit-or-delete-a-code)
- [Limits](#limits)

## Add a code

1. Slice the plate and open the Preview.
2. Move a slider to the place where the code should run:
    - The vertical **layers slider** places it [before a layer](#before-a-layer).
    - The horizontal **moves slider** places it [inside a layer](#inside-a-layer).
3. Right-click the handle of the slider and choose an option.
4. Slice the plate again.

| Option | What it does |
| --- | --- |
| Add Pause | Runs the [Pause G-code](printer_machine_gcode#pause-g-code) of the printer. |
| Add Custom G-code | Runs the G-code you write. |
| Add Custom Template | Runs the [Template Custom G-code](printer_machine_gcode#template-custom-g-code) of the printer. Only shown if the printer has one. |
| Jump to layer / Jump to move | Moves the slider to the number you enter. |
| Change Filament | Prints with the chosen filament until the next change. Only shown with more than one filament. |

The codes are saved in the project.

## Before a layer

Use the layers slider to run the code before the selected layer is printed.

The code is kept at its height, not at its layer number. If you change the layer height, it runs before the layer nearest to that height.  
A filament change starts at the first layer that reaches that height.

Each layer can have one code before it.

## Inside a layer

> [!IMPORTANT]
> NEW FEATURE: **Pauses, custom G-code and filament changes inside a layer**  
> Available in: [Nightly builds](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/nightly-builds).

Use the moves slider to run the code in the middle of a layer, right after the selected move. For example, after the walls and before the infill.

1. Select the layer with the layers slider.
2. Move the moves slider until the Preview shows everything that should print before the code.
3. Right-click its handle and choose an option.

![moves_slider_menu](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/preview-sliders/moves_slider_menu.png?raw=true)

In this example, the filament changes in the middle of the infill and changes back before the layer ends:

![moves_slider_filament_change](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/preview-sliders/moves_slider_filament_change.png?raw=true)

The code stays at the same point of the layer when you slice again. If you change the model or a setting and that point is no longer printed, the code runs after the same length of extrusion in that layer.

> [!TIP]
> Check the place of the code in the Preview after changing the model or its settings.

On the layers slider, a filled label marks a code before the layer and an outlined label marks a code inside it. A layer with both shows only the filled label. Hover over the mark to see the codes of the layer, or click it to go to that layer.

![layers_slider_labels](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/preview-sliders/layers_slider_labels.png?raw=true)

> [!WARNING]
> Older versions of OrcaSlicer don't know the place inside the layer and run the code before the layer.

## Edit or delete a code

Move the slider to the code and right-click its handle. The menu then shows the options to edit or delete it.  
Slice the plate again to apply the change.

## Limits

- Codes are not available when the [print sequence](others_settings_special_mode#print-sequence) is `By object`.
- **Change Filament** needs all the objects of the plate to print with a single filament.
- **Change Filament** inside a layer also needs the supports and the prime tower to use that same filament, and no mixed filaments.
- With [Spiral vase](others_settings_special_mode#spiral-vase), a layer with a code inside prints flat.
- [Scarf joint seams](quality_settings_seam#scarf-joint-seam) and [Z contoured](quality_settings_z_contouring) paths are not split: the code runs before them.
