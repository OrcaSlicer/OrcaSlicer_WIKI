# Infill rotation template metalanguage

[Mode](option_mode): `Advanced`.  
[Variables](built_in_placeholders_variables): `sparse_infill_rotate_template`, `solid_infill_rotate_template`.  
[Type](option_type#text): `Text`.  
[CLI Example](cli_mode#setting-overrides): `--sparse-infill-rotate-template=value` (same pattern for the other variables above).  
This metalanguage defines the [direction](strength_settings_infill#direction-and-rotation), position, density and number of lines of the infill [patterns](strength_settings_patterns) layer by layer.

- [How a template works](#how-a-template-works)
    - [Parts of an instruction](#parts-of-an-instruction)
        - [Start and end values](#start-and-end-values)
    - [Quick examples](#quick-examples)
- [Angle](#angle)
- [Position and shift](#position-and-shift)
- [Density and multiline](#density-and-multiline)
    - [D and d](#d-and-d)
    - [Changing the density](#changing-the-density)
    - [Changing the multiline](#changing-the-multiline)
- [Height](#height)
    - [Joints](#joints)
    - [Length](#length)
    - [Shell layers](#shell-layers)
- [Runtime instructions](#runtime-instructions)
- [Supported patterns](#supported-patterns)
- [Complex template examples](#complex-template-examples)
- [Credits](#credits)

## How a template works

A template is a list of instructions separated by commas or spaces. Each instruction prints **one layer**, unless it has a [height](#height). When the list ends, it starts again from the first instruction, until the top of the model.

- When a template is set, the infill [direction](strength_settings_infill#direction) setting is ignored and the template starts at 0° (the X axis).
- A value **without a sign** is absolute: the infill goes to that value. A value with `+` or `-` is relative: it is added to the current one. Because `-` means relative, a negative absolute value is written with `_`.
- Decimals use a point: `22.5`. The field formats the text when you leave it, and removes what it doesn't recognize.
- Upper and lower case letters have different meanings.

> [!TIP]
> Two options in **Preferences → Control → Infill rotation template** correct the text as you enter it. Both are off by default:
>
> - **Decimal separator corrector** changes a decimal comma to a point. With it on, separate the instructions with a comma and a space.
> - **Keyboard layout corrector** changes letters typed with a non-Latin keyboard layout to the Latin ones in the same position.

> [!NOTE]
> All examples are shown on a 20x20x20 mm cube with 100 layers of 0.2 mm, without walls, top and bottom shells or infill anchors, using the [Aligned Rectilinear](strength_settings_patterns#aligned-rectilinear) pattern at 5% density unless another one is given.

### Parts of an instruction

An instruction is written without spaces. The first three parts can be combined in any order and more than once. The height and the runtime parts go last.

| Part | What it does | Examples |
| --- | --- | --- |
| [Angle](#angle) | Turns the infill | `45`, `+30`, `X5A45` |
| [Position and shift](#position-and-shift) | Moves the infill | `X10`, `Y+2`, `45X10Y_5` |
| [Density and multiline](#density-and-multiline) | Changes the density or the number of lines (sparse infill only) | `D15%`, `D2:`, `d+10%` |
| [Height](#height) | Applies the change over several layers | `+45/50%`, `+15#10` |
| [Runtime](#runtime-instructions) | Repeats the instruction, runs it only once or uses it only to set values | `10*5`, `45!`, `5*` |

You can add `;` between the parts to make long instructions easier to read. It has no effect: `+90;D50%;X+10;/100%` is the same as `+90D50%X+10/100%`.

> [!TIP]
> Write an absolute value before a relative one of the same kind: `D50%D-40%/100%` starts at 50% and goes down to 10%.

#### Start and end values

Two absolute values of the same kind in one instruction are the **start** and the **end** of its [height](#height), so you don't need to calculate the difference. This works for the angle, each direction of the position, the density and the number of lines:

| Instruction | Result | Same as |
| --- | --- | --- |
| `90A220/50%` | Turns from 90° to 220° | `90A+130/50%` |
| `0X_5X5/100%` | Moves from -5 mm to 5 mm along the X axis | `0X_5X+10/100%` |
| `0D50%D10%/100%` | Reduces the density from 50% to 10% | `0D50%D-40%/100%` |
| `0D1:D3:/100%` | Goes from 1 to 3 lines | `0D1:D+2:/100%` |

The infill goes straight from one value to the other: `0A300/50%` turns 300° counterclockwise, not 60° clockwise. Without a height, only the end value is used.

An absolute value written **after** a relative one, or after a start and an end, is the value the **next instruction** starts from. It doesn't change the range itself:

| Instruction | Range | The next instruction starts from | Same as |
| --- | --- | --- | --- |
| `90A+15A100/50%` | 90° to 105° | 100° | `90A+15/50%, 100*` |
| `90A100A5/50%` | 90° to 100° | 5° | `90A100/50%, 5*` |
| `+22.5A0C50%` | 22.5° from the current angle, and back | 0° | `+22.5C50%, 0*` |
| `90X+10A220X0/100%` | 90° to 220°, moving 10 mm to the right | 220°, at the center of the model | `90X+10A220/100%, X0*` |

An absolute position sets both directions, so one that isn't written goes to 0.

> [!IMPORTANT]
> NEW FEATURE: **Start, end and next values**  
> Available in: [Nightly builds](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/nightly-builds).

### Quick examples

- `0` - fixed direction at 0° (X-axis)
- `0, 90` - alternate 0° and 90° each layer
- `0, 15, 30` - alternate 0°, 15° and 30° each layer
- `+90` - rotate 90° each layer (sequence 90°, 180°, 270°, 0° ...)
- `+45` - rotate 45° each layer for higher dispersion
- `+30/50%` - linearly rotate by 30° over the next 50% of model height
- `90A220/50%` - linearly rotate from 90° to 220° over 50% of the model height
- `+45/10#` - linearly rotate by 45° across 10 standard layers
- `+15#10` - rotate +15° and keep that angle for 10 layers; repeats every 10 layers
- `B!, +30` - skip the first bottom shell layers from rotation, then rotate 30° per layer
- `0, +30, +90` - use a repeating sequence of 0°, +30°, +90°
- `0y+8/100%` - lean the infill, moving it 8 mm sideways over the model height
- `0D30%D-20%/100%` - reduce the density from 30% at the bottom to 10% at the top

## Angle

An instruction can start with a number, which is the angle in degrees. Anywhere else, write `A` before it: `X5A45`.

| Form | Meaning | Examples |
| --- | --- | --- |
| `α` | Absolute angle, counterclockwise from the X axis | `45`, `22.5` |
| `_α` | Absolute negative angle | `_45` |
| `+α` | Turn counterclockwise | `+30` |
| `-α` | Turn clockwise | `-30` |
| `α%` | Percentage of a full turn (360°) | `25%` = 90°, `+15%` = +54° |
| `α:β` | Fraction of half a turn (180°) | `1:2` = 90°, `+5:8` = +112.5° |
| `α:β%` | Fraction of a full turn (360°) | `+1:5%` = +72° |

Absolute angles set the direction of each layer:

- `0`  
  ![0](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/0.png?raw=true)
- `45`  
  ![45](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/45.png?raw=true)
- `90`, or `25%`  
  ![90](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/90.png?raw=true)
- `0, 30` - alternates 0° and 30°.  
  ![0-30](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/0-30.png?raw=true)

Relative angles turn each layer from the previous one:

- `+30` - the angles are 30, 60, 90, 120, 150, 180 ... As a line looks the same after half a turn, it is equivalent to `30, 60, 90, 120, 150, 0`.  
  ![+30](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/+30.png?raw=true)
- `+45` - equivalent to `45, 90, 135, 0`.  
  ![+45](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/+45.png?raw=true)
- `+90` - equivalent to `90, 0`.  
  ![+90](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/+90.png?raw=true)
- `+150` - an angle that puts consecutive layers in very different directions: 150, 300, 90, 240, 30, 180 ...
- `+15%` - turns 54° each layer: 54, 108, 162, 216, 270, 324, 18 ...
- `+30, +90` - the angles are 30, 120, 150, 240, 270, 0 ...  
  ![+30+90](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/+30+90.png?raw=true)
- `0, +30, +90` - as the first angle is absolute, the sequence is always 0, 30, 120.  
  ![0+30+90](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/0+30+90.png?raw=true)

## Position and shift

The letters move the infill, and its center of rotation, from the center of the model.

| Letter | Direction |
| --- | --- |
| `X`, `Y` | Along the X or Y axis |
| `x` | Along the infill lines |
| `y` | Across the infill lines |
| `XY`, `xy` | The same distance in both directions |
| `X-Y`, `x-y` | The same distance in both directions, with the second one reversed |

As with the angle, `X5` and `X_5` are absolute positions, and `X+5` and `X-5` are shifts from the current one. Fractions are also accepted: `X1:2` is 0.5 mm.

| Unit | Meaning | Example |
| --- | --- | --- |
| None or `mm` | Millimeters | `X10`, `X10mm` |
| `c` or `cm` | Centimeters | `Y1.5cm` |
| `m` | Meters | `X0.01m` |
| `"` | Inches | `X1"` |
| `'` | Feet | `X0.1'` |
| `%` | Percentage of the model height | `y+10%` |
| `&` | Infill line widths | `y+2&` |
| `@` | Distance between infill lines at the current density | `y+1@` |

Examples:

- `45X5Y_3` - lines at 45°, with the infill centered 5 mm to the right and 3 mm to the front of the model center.
- `0y+8/100%` - moves the lines 8 mm sideways over the model height, so the infill leans.  
  ![shift-lean](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/shift-lean.png?raw=true)
- `0Y+8C100%` - moves the lines 8 mm and back, following a [half circle](#joints).  
  ![shift-arc](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/shift-arc.png?raw=true)
- `+90/100%` - turns the infill around the center of the model.  
  ![turn-center](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/turn-center.png?raw=true)
- `0X6*!, +90/100%` - moves the center of rotation 6 mm to the right first, then turns around it.  
  ![turn-shifted](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/turn-shifted.png?raw=true)

> [!TIP]
> Set an absolute position in an instruction of its own that [runs once](#runtime-instructions), as in the last example. Otherwise the shift starts again from that position every time the template repeats, and leaves gaps between layers.

> [!NOTE]
> With [Align directions to model](strength_settings_advanced#align-directions-to-model), the angles, positions and shifts follow the model when you rotate it on the plate.

## Density and multiline

These instructions change the [density](strength_settings_infill#sparse-infill-density) and the [number of lines](strength_settings_infill#fill-multiline) of the sparse infill. They have no effect on solid infill. What the template doesn't set keeps the value of its setting.

| Form | Meaning | Examples |
| --- | --- | --- |
| `Dρ%` | Set the density | `D15%` |
| `D+ρ%`, `D-ρ%` | Increase or reduce the density | `D+20%`, `D-10%` |
| `Dμ:` | Set the number of lines | `D2:` |
| `D+μ:`, `D-μ:` | Increase or reduce the number of lines | `D+1:/50%` |
| `Dμ:ρ%` | Set the number of lines and the density | `D3:15%` |

> [!IMPORTANT]
> The `:` tells the number of lines apart from the density. `D2:` prints 2 lines, while `D2` is a density of 2%.

> [!NOTE]
> A density without `%` that is not greater than 1 is a fraction: `D0.15` is 15%, and `D1` is 100%. The result always stays between 0% and 100%, and at least one line is printed.

### D and d

Both letters accept the same values. They differ in what stays the same when several lines are printed together:

- `D` keeps the **distance** between the groups of lines, so more lines use more material.
- `d` keeps the **amount of material**, so more lines are placed further apart. It works like the Sparse infill density and Fill multiline settings.

For example, with a line spacing of 0.5 mm:

| Instruction | Lines in a group | Distance between groups | Total density |
| --- | :---: | :---: | :---: |
| `D1:20%` | 1 | 2.5 mm | 20% |
| `D2:20%` | 2 | 2.5 mm | 40% |
| `D3:20%` | 3 | 2.5 mm | 60% |
| `d1:20%` | 1 | 2.5 mm | 20% |
| `d2:20%` | 2 | 5 mm | 20% |
| `d3:20%` | 3 | 7.5 mm | 20% |

These are `0D3:` and `0d3:` with the Sparse infill density set to 15%:

| `0D3:` | `0d3:` |
| :---: | :---: |
| ![three-lines-same-distance](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/three-lines-same-distance.png?raw=true) | ![three-lines-same-density](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/three-lines-same-density.png?raw=true) |

> [!WARNING]
> With `d`, write the number of lines before the density, or both together: `d3:20%`. After `d20%`, an instruction such as `D3:` multiplies the material by 3.

### Changing the density

With a [height](#height), the density changes gradually. Two joints are straight, but in different ways:

- `/` changes the **density** evenly. The distance between lines grows slowly at high densities and quickly at low ones.
- `\` changes the **distance between lines** evenly, so the infill walls are straight.

| `0D30%D-25%/100%` | `0D30%D-25%\100%` |
| :---: | :---: |
| ![density-linear](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/density-linear.png?raw=true) | ![density-straight](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/density-straight.png?raw=true) |

### Changing the multiline

The number of lines can also change with the height. As only whole lines can be printed, the value is rounded on each layer:

- `:` changes the lines and the density in **steps**.
- `=` changes the distance between lines **gradually**.

These examples start at a Sparse infill density of 20% and add one line over each half of the model:

| Instruction | Result | View |
| --- | --- | --- |
| `0D+1:/50%` | 1, 2 and 3 lines at the same distance. The walls line up. | ![add-lines-same-distance](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/add-lines-same-distance.png?raw=true) |
| `0D+1=/50%` | The number of lines stays as set in Fill multiline (1 here). They get further apart as the value grows. | ![add-lines-same-distance-gradual](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/add-lines-same-distance-gradual.png?raw=true) |
| `0d+1:/50%` | 1, 2 and 3 lines, with the same amount of material. The distance changes in steps. | ![add-lines-same-density](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/add-lines-same-density.png?raw=true) |
| `0d+1=/50%` | 1, 2 and 3 lines, with the distance changing on every layer. | ![add-lines-same-density-gradual](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/add-lines-same-density-gradual.png?raw=true) |

Values are rounded to the nearest whole number of lines. Write `<` before the `:` or `=` to round down, or `>` to round up:

- `0D+1:/50%` - 2 lines from 25% to 75% of the height, then 3 lines.
- `0D+1<:/50%` - 1 line in the first half, and 2 lines in the second one.
- `0D+1>:/50%` - 2 lines in the first half, and 3 lines in the second one.

> [!NOTE]
> The template keeps the exact value between instructions, even if it isn't a whole number. With `d`, the density is divided by that exact value: `d2.5:20%` prints 3 lines, but at 20% / 2.5 x 3 = 24%.

> [!WARNING]
> Below 0.5 lines, the density is 0% until the value rises again. Check templates that remove lines, such as `D-1:/10`, in the preview.

## Height

A height applies the change over several layers instead of one. It is written after the angle, shift and density, as a [joint](#joints) sign followed by a [length](#length): `+45/50%` turns 45° in a straight line over half the model.

The range ends at the exact height given. A layer belongs to the range where its bottom is.

### Joints

The joint sign is the shape of the change. It works in the same way for the angle, the position and the density. A `-` after the sign reverses the shape, so the range begins at the final value and ends at the initial one.

These are all shown with `+22.5` over 50% of the height, twice:

| Joint | Shape | Example | View |
| --- | --- | --- | --- |
| `/` | Straight line | `+22.5/50%` | ![linear-joint](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/linear-joint.png?raw=true) |
| `\` | Straight line, for a [density change](#changing-the-density) | | |
| `#` | No transition, at the final value | `+22.5#50%` | ![multiple-joint](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/multiple-joint.png?raw=true) |
| `#-` | No transition, at the initial value | `+22.5#-50%` | ![multiple-joint-initial-angle](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/multiple-joint-initial-angle.png?raw=true) |
| `M` | No transition, at the middle value. | `+22.5M50%` | ![multiple-joint-middle-angle](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/multiple-joint-middle-angle.png?raw=true) |
| `N` | Sine, vertical at both ends | `+22.5N50%` | ![v-sinus-joint](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/v-sinus-joint.png?raw=true) |
| `n` | Sine, vertical at both ends, softer | `+22.5n50%` | ![v-sinus-joint-lazy](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/v-sinus-joint-lazy.png?raw=true) |
| `Z` | Sine, horizontal at both ends | `+22.5Z50%` | ![z-h-sinus-joint](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/z-h-sinus-joint.png?raw=true) |
| `z` | Sine, horizontal at both ends, softer | `+22.5z50%` | ![h-sinus-joint-lazy](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/h-sinus-joint-lazy.png?raw=true) |
| `$` | Arcsine | `+22.5$50%` | ![arcsinus-joint](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/arcsinus-joint.png?raw=true) |
| `L` | Quarter circle, horizontal to vertical | `+22.5L50%` | ![vh-quarter-joint](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/vh-quarter-joint.png?raw=true) |
| `l` | Quarter circle, vertical to horizontal | `+22.5l50%` | ![hv-quarter-joint](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/hv-quarter-joint.png?raw=true) |
| `U` | Square function | `+22.5U50%` | ![squared-joint](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/squared-joint.png?raw=true) |
| `u-` | Square function, inverse | `+22.5u-50%` | ![squared-joint-inverse](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/squared-joint-inverse.png?raw=true) |
| `Q` | Cubic function | `+22.5Q50%` | ![cubic-joint](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/cubic-joint.png?raw=true) |
| `q-` | Cubic function, inverse | `+22.5q-50%` | ![cubic-joint-inverse](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/cubic-joint-inverse.png?raw=true) |
| `~` | Random, over the whole range | `+22.5~50%` | ![random-joint](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/random-joint.png?raw=true) |
| `^` | Random, around the straight line | `+22.5^50%` | ![pseudorandom-joint](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/pseudorandom-joint.png?raw=true) |

Older templates may use `|`, which is the same as `M`.

The following joints change direction inside the range, so they can go to a value and **come back**. They are shown with an absolute angle, so that every range starts from the same place:

| Joint | Shape | Example | View |
| --- | --- | --- | --- |
| `C` | Half circle: goes to the final value and returns to the initial one | `0A+22.5C50%` | ![half-circle-joint](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/half-circle-joint.png?raw=true) |
| `C-` | Half circle: goes to the initial value and returns to the final one | `0A+22.5C-50%` | ![half-circle-joint-reversed](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/half-circle-joint-reversed.png?raw=true) |
| `O` | Cosine wave: starts at the final value, reaches the initial one at the middle and returns | `0A+22.5O50%` | ![cosine-joint](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/cosine-joint.png?raw=true) |
| `O-` | Cosine wave, starting at the initial value | `0A+22.5O-50%` | ![cosine-joint-reversed](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/cosine-joint-reversed.png?raw=true) |
| `o` | Sine wave: starts at the middle value and goes to the final one first | `0A+22.5o50%` | ![sine-wave-joint](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/sine-wave-joint.png?raw=true) |
| `o-` | Sine wave, going to the initial value first | `0A+22.5o-50%` | ![sine-wave-joint-reversed](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/sine-wave-joint-reversed.png?raw=true) |

> [!IMPORTANT]
> After these joints, the template continues from the final value, even if the infill ended somewhere else. Start with an absolute angle, as in these examples, undo the turn without printing a layer: `+22.5C50%, -22.5*`, or [set the next angle](#start-and-end-values) in the same instruction: `+22.5A0C50%`.

### Length

| Form | Meaning | Examples |
| --- | --- | --- |
| `ℕ` | Number of layers | `+22.5/50` |
| `ℕ%` | Percentage of the model height | `+22.5/50%` |
| `ℕ#` | Height of ℕ layers at the [Layer height](quality_settings_layer_height#layer-height) setting | `+45/10#` |
| `ℕmm`, `ℕcm`, `ℕm` | Millimeters, centimeters, meters | `+30/5mm`, `+30/1cm` |
| `ℕ"`, `ℕ'` | Inches, feet | `+30/0.5"` |
| `ℕ&` | Infill line widths | `+30/10&` |
| `ℕ@` | Distances between infill lines at the current density | `+30/1@` |

A fraction can replace the number: `+30/1:3%` is a third of 1%, and `+30/100:3%` is a third of the model height.

- `+22.5/50` - turns 22.5° over 50 layers.  
  ![infill-counting](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/infill-counting.png?raw=true)
- `+22.5/-50` - the same turn, reversed.  
  ![infill-counting-flipped](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/infill-counting-flipped.png?raw=true)
- `+45/100` - turns 45° over the 100 layers of the model, the same as `+45/100%` here.  
  ![+45-100](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/+45-100.png?raw=true)
- `+45/50` - as the height is halved, the turn happens twice and the final angle is 90°.  
  ![+45-50](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/+45-50.png?raw=true)
- `-50%Z1cm` - turns 180° clockwise over one centimeter, following a sine.

### Shell layers

`B` and `T` take the number of layers from the [Bottom shell layers and Top shell layers](strength_settings_top_bottom_shells#shell-layers) settings. The shell thickness settings are not considered.

| Form | Meaning |
| --- | --- |
| `B`, `T` | Repeat the instruction once per bottom or top shell layer. With 3 bottom layers, `+10B` is the same as `+10, +10, +10`. |
| `/B`, `/T` | A range of as many layers as the bottom or top shell has. |
| `/B#`, `/T#` | The same, measured as a height with the Layer height setting. |
| `/B-` | A range that ends where the bottom shell ends. |
| `/T_` | A range that ends where the top shell begins. |
| `/T-` | A range that ends one layer higher than `/T_`, after the first top shell layer. |

As `/B-`, `/T_` and `/T-` end at a fixed height, use them once per template, with a `!` when something else follows.

Any other [joint](#joints) can replace the `/`.

- `B!, +30` - keeps the bottom shell layers without rotation, then turns 30° each layer.
- `+30/1cm, T` - turns 30° over one centimeter, then keeps the angle for as many layers as the top shell has.
- `B!, +90/T_` - turns 90° between the bottom and the top shell.

## Runtime instructions

| Form | Meaning |
| --- | --- |
| `*` | Set the values without printing a layer. |
| `*ℤ` | Repeat the instruction ℤ times. Relative values are only added once. |
| `!` | Run the instruction only the first time. It must be the last character. |

- `5, 10, +20` - without runtime instructions, the angles are 5, 10, 30, 5, 10, 30 ...
- `5, 10*, +20` - 10° is only the start for the next instruction: 5, 30, 5, 30 ...
- `5, 10!, +20` - 10° is printed once: 5, 10, 30, 5, 25, 5, 25 ...
- `5, 10*!, +20` - 10° is used once, without printing it: 5, 30, 5, 25, 5, 25 ...
- `5, 10*3, +20` - 10° is printed 3 times: 5, 10, 10, 10, 30, 5, 10, 10, 10, 30 ...
- `+10/2*5` - the same range of 2 layers is printed 5 times: 5, 10, 5, 10 ... Then it goes on from 10°: 15, 20, 15, 20 ...

> [!NOTE]
> `*` can go before or after the height. If both places have a repeat count, only the second one is used.

## Supported patterns

| Pattern | Angle | Position and shift | Density | Multiline |
| --- | :---: | :---: | :---: | :---: |
| Rectilinear, Aligned Rectilinear, Zig Zag, Cross Zag, Line | Yes | Yes | Yes | Yes |
| Grid, Triangles, Tri-hexagon, Cubic, Quarter Cubic | Yes | Yes | Yes | Yes |
| Lateral Honeycomb, Lateral Lattice | Yes | Yes | Yes | Yes |
| Hilbert Curve, Archimedean Chords, Octagram Spiral | Yes | Yes | Yes | Yes |
| Honeycomb, 3D Honeycomb, Cross Hatch | Yes | No | Yes | Yes |
| Gyroid, TPMS-D, TPMS-FK | Yes | No | Yes | Yes |
| Concentric | No | No | Yes | Yes |
| Locked Zag | Yes | Yes | No | No |
| Lightning | No | No | No | Yes |
| Adaptive Cubic, Support Cubic | No | No | No | No |

- The template is not available for Adaptive Cubic and Support Cubic.
- Rectilinear, Zig Zag, Cross Zag, Locked Zag and Line normally turn 90° on every other layer. With a template they don't: like Aligned Rectilinear, they only take the angle from the template. To alternate them, use `0, 90`.
- Locked Zag takes its density from its own skin and skeleton settings.
- With a template, Hilbert Curve is drawn as a spiral of small Hilbert curves around the center, so that it can turn.

> [!TIP]
> Use Aligned Rectilinear for templates that turn, move or lean the infill gradually. Patterns that already change from one layer to the next, such as Gyroid or Cubic, can lose their support when they are turned.

## Complex template examples

- `+10L25%, -10l25%, -10L25%, +10l25%` - one sine period with an amplitude of 10°.  
  ![10period](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/10period.png?raw=true)
- `+30/-10#` - reversed turns of 30° over the height of 10 standard layers.  
  ![+30-10](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/+30-10.png?raw=true)
- `+360~100%`, or `+100%~100%` - a random direction on each layer.  
  ![+360-100p](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/+360-100p.png?raw=true)
- `0A+45y+5C100%` - turns and moves the infill, and comes back.  
  ![turn-shift-arc](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/turn-shift-arc.png?raw=true)
- `0D5%D+20%q100%` - starts at 25% density and drops quickly to 5%.  
  ![density-cubic](https://github.com/OrcaSlicer/OrcaSlicer_WIKI/blob/main/images/fill/Template-metalanguage/density-cubic.png?raw=true)

## Credits

- **Feature author:** [@pi-squared-studio](https://github.com/pi-squared-studio).
