# Pressure Advance

[Pressure Advance](material_flow_ratio_and_pressure_advance#pressure-advance) calibration helps compensate for the lag in extrusion pressure that occurs when the print head changes speed. Properly calibrated Pressure Advance can significantly improve print quality, especially during rapid acceleration and deceleration.

OrcaSlicer includes three approaches for calibrating the Pressure Advance value. Each method has its own advantages and disadvantages. It is important to note that each method has two versions: one for a direct-drive extruder and one for a Bowden extruder. Make sure to select the appropriate version for your test.

> [!TIP]
> Follow the recommended calibration order in the [Calibration Guide](calibration_guide).

> [!WARNING]
> **Marlin Printers:** Linear Advance must be enabled in firmware (M900).  
> **Not all printers have it enabled by default.**

> [!WARNING]
> **Bambulab Printers:** make sure you do not select the 'Flow calibration' option.
> ![flowrate-Bambulab-uncheck](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/Flow-Rate/flowrate-Bambulab-uncheck.png?raw=true)

- [Calibration](#calibration)
    - [Tower method](#tower-method)
    - [Pattern method](#pattern-method)
    - [Line method](#line-method)

## Calibration

You can use different methods to calibrate the Pressure Advance value, each with its own advantages and disadvantages.

The results from these methods should be saved to the material profile.  
![pressure_advance_enable](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/pa/pressure_advance_enable.png?raw=true)

> [!NOTE]
> The tests don't use the Pressure Advance value saved in the filament profile. The values printed come only from **Start PA**, **End PA** and **PA step** in the test window.  
> The result is therefore the new value itself: enter it in place of the old one, don't add the two together.

> [!TIP]
> Consider using the [Adaptive Pressure Advance](adaptive_pressure_advance_calib) method for more accurate results.  
> Especially for high-speed printers.

> [!NOTE]
> On a [belt printer](belt_printing), only the [Tower method](#tower-method) is available. The Pattern and Line methods are disabled.

### Tower method

The tower method may take a bit more time to complete, but it does not rely on the quality of the first layer.

1. Select the printer, filament, and process you would like to use for the test.
2. Examine each corner and seams of the print and mark the height that yields the best overall result.  
   The Pressure Advance value rises progressively from the start value at the bottom of the tower to the end value at the top, one step per millimetre of height. The tower is cut to fit the range you requested, so the top of the tower is the end value and it is never exceeded.
3. In this example a height of 8 mm was selected, so the Pressure Advance value should be calculated as `PressureAdvanceStart + (PressureAdvanceStep x measured)`; example: `0 + (0.002 x 8) = 0.016`.  
   ![pa-tower](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/pa/pa-tower.jpg?raw=true)  
   ![pa-tower-preview](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/pa/pa-tower-preview.png?raw=true)  
   ![pa-tower-measure](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/pa/pa-tower-measure.jpg?raw=true)  
   ![pa-tower-measure](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/pa/pa-tower-measure.png?raw=true)

> [!TIP]
> @ItsDeidara has created an HTML tool to help with these calculations. Check it out if you find the equations confusing: [Orca-Slicer-Assistant](https://github.com/ItsDeidara/Orca-Slicer-Assistant).

### Pattern method

The pattern method is adapted from [Andrew Ellis' pattern method generator](https://ellis3dp.com/Pressure_Linear_Advance_Tool/), which was itself derived from the [Marlin pattern method](https://marlinfw.org/tools/lin_advance/k-factor.html) developed by [Sineos](https://github.com/Sineos/k-factorjs).

The test configuration window allows the user to generate one or more tests in a single project. Multiple tests will be placed on the plate with extra plates added if needed.

- **Single test**:  
  ![pa-pattern-single](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/pa/pa-pattern-single.png?raw=true)
- **Batch mode testing**: multiple tests on a single plate.  
  ![pa-pattern-batch](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/pa/pa-pattern-batch.png?raw=true)

Once a test is generated, one or more small rectangular prisms will be placed on the plate, one for each test case. The prism object serves a few purposes:

- The test pattern itself is added in as custom G-Code at each layer, same as you could do by hand. The rectangular prism provides the layers in which to insert that G-Code. This also means that **you'll see the full test pattern when you move to the Preview pane:**  
  ![pa-pattern-batch-plater](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/pa/pa-pattern-batch-plater.png?raw=true)
- The prism acts as a handle, enabling you to move the test pattern wherever you'd like on the plate by moving the prism.
- Each test object is pre-configured with target parameters which are reflected in the object's name. Test parameters may be adjusted for each prism individually via the object list pane:  
  ![pa-pattern-batch-objects](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/pa/pa-pattern-batch-objects.png?raw=true)

Next, Ellis' generator provided the ability to adjust specific printer, filament, and print profile settings. You can make these same changes in OrcaSlicer by adjusting the settings in the Prepare pane as you would with any other print. When you initiate the calibration test, Ellis' default settings are applied. A few things to note about these settings:

- Ellis specified line widths as a percent of nozzle diameter. The Orca pattern method does the same to provide its suggested defaults, making use of Ellis' percentages in combination with your specified nozzle diameter.
- In terms of line width, the pattern only makes use of the `Default` and `First layer` widths.
- In terms of speed, the pattern only uses the `First layer speed -> First layer` and `Other layers speed -> Outer wall` speeds.
- The infill pattern beneath the numbers cannot be changed because it's not actually an infill pattern pulled from the settings. All of the pattern G-Code is custom written, so that "infill" is, effectively, hand-drawn and not processed through the usual channels that would enable Orca to recognize it as infill.

#### Reading the pattern

Each V-shaped line of the pattern is printed with its own Pressure Advance value. The first one uses **Start PA**, and each following one adds one **PA step**.

![apa-test](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/pa/apa-test.png?raw=true)

1. Compare the corners, at the tip of each V. [Identifying the right PA](adaptive_pressure_advance_calib#identifying-the-right-pa) has close-up photos of each case.
    - **Too low:** the corner bulges outwards.
    - **Too high:** gaps appear between the walls at the corner.
    - **Best:** the corner is the sharpest one, with no bulge and no gaps.
2. Read the value next to the best line. Only every second line has a number, so a line without one is halfway between its two neighbors. In the image above, the line between `0.04` and `0.05` was printed with `0.045`.  
   The last two numbers are not Pressure Advance values. They are the flow rate (27.13 mm³/s) and the acceleration (12000 mm/s²) of the test.
3. Enable **Pressure advance** in the filament settings, enter the value and save the filament profile.

> [!TIP]
> If the last line is the best one, print the test again with a higher **End PA**. For a more precise value, print it again with a smaller **PA step** and a range close to the best line.

### Line method

The line method is quick and straightforward to test. However, its accuracy depends heavily on the quality of your first layer. It is suggested to turn on bed mesh leveling for this test.

Steps:

1. Select the printer, filament, and process you would like to use for the test.
2. Print the project and check the result. Choose the value corresponding to the most even line and update your Pressure Advance value in the filament settings.
3. In this test, a Pressure Advance value of `0.016` appears to be optimal.  
   ![pa-lines](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/pa/pa-lines.png?raw=true)  
   ![pa-line-0-016](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/pa/pa-line-0-016.png?raw=true)
