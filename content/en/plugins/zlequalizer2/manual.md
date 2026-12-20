---
title: Manual
description: How to use ZL Equalizer 2
weight: 2
---

## Tutorial Video

{{< youtube "VzmNqjWfE2Y" >}}

## About

ZL Equalizer 2 is a dynamic equalizer plugin with the following key features:

- **Unmatched Versatility**: Sculpt your sound with 6 filter structures, 11 filter types, 5 stereo modes, 7 variable slopes, and up to 24 frequency bands.
- **Integrated Dynamic Control**: Go beyond static EQ with adjustable threshold, attack, release, and side-chain filters for powerful dynamic equalization.
- **Pristine Precision**: 64-bit floating-point processing and advanced de-cramping technique deliver outstanding performance, ensuring exceptional clarity from the deepest lows to the highest highs.
- **Intuitive Workflow**: A carefully designed interface with an interactive spectrum graph, smart collision detection, and smooth animations makes equalization fast and fluid.

## Top Panel

___

<p float="left">
  <img src="/images/pcommon/zlaudio.svg" width="20pt" />
  <img src="/images/zlequalizer2/logo.svg" width="20pt" />
</p>

Toggles the [UI settings panel](#ui-setting-panel).

___

<p float="left">
  <img src="/images/pcommon/collections_bookmark.svg" width="20pt"/>
</p>

Toggles the [preset browser](#preset-manager-panel).

___

**`Analyzer`**

Toggles the [Analyzer Setting Panel](#analyzer-setting-panel).

___

<p float="left">
  <img src="/images/zlequalizer2/match.svg" width="20pt"/>
</p>

Toggles the [EQ Match Panel](#eq-match-panel).

___

**Filter Structure**

Selects the filter structure.

- [`Minimum Phase`](#minimum-phase) uses a classic digital filter structure. Avoid aggressive automation.
- [`State Variable`](#state-variable) is a stable structure used in synth filters and crossovers. It handles aggressive automation but introduces a large phase shift.
- [`Parallel`](#parallel) processes gentle Shelf and Peak filters in parallel for efficient, natural dynamic processing.
- [`Matched Phase`](#matched-phase) emulates the magnitude and phase response of an analog prototype. Do not automate filter parameters in this mode.
- [`Mixed Phase`](#mixed-phase) emulates the magnitude response of an analog prototype and reduces high-frequency phase shift. Do not automate filter parameters in this mode.
- [`Zero Phase`](#zero-phase) emulates the magnitude response of an analog prototype and reduces mid- and high-frequency phase shift. Do not automate filter parameters in this mode.

___

**`Output`**

Toggles the [output settings panel](#output-setting-panel). Scroll over the percentage on the left to adjust the filter gain scale. Scroll over the dB reading on the right to adjust the output gain.

___

<p float="left">
  <img src="/images/pcommon/external-side.svg" width="20pt"/>
</p>

Toggles the external side-chain input. To use another track for dynamic EQ or [EQ Match](#eq-match-panel), route it to the plugin’s side-chain in your DAW and enable this button.

___

<p float="left">
  <img src="/images/pcommon/bypass.svg" width="20pt"/>
</p>

Toggles plugin bypass.

___

## Center Panel

The center panel consists of a spectrum analyzer, filter response curves, filter buttons, a floating window, and a decibel scale.

#### Spectrum Analyzer

The spectrum analyzer shows the spectrum of the input/output/side-chain signal and collision areas (optional). You can control it via the [Analyzer Setting Panel](#analyzer-setting-panel).

#### Filter Response Curves

The filter response curves show the magnitude response of each single band and the magnitude response of each stereo placement.

#### Filter Buttons

The filter buttons are attached to filter response curves. You can drag them to change filter parameters. See more info in [UI Controls](#ui-controls).

Double-click the spectrum to add a band at that position. Hold `Ctrl/Command` as you double-click to enable dynamics on filter types that support them.

#### Floating Window

The floating window is attached to the filter button of the selected band. You can control some filter parameters through this window.

| Icon                                                         | Filter Type  | Icon                                                      | Stereo Placement |
| ------------------------------------------------------------ | ------------ | --------------------------------------------------------- | ---------------- |
| <img src="/images/pcommon/peak.svg" width="20pt"/>      | `Peak`       | <img src="/images/pcommon/stereo.svg" width="20pt"/> | `Stereo`         |
| <img src="/images/pcommon/lowshelf.svg" width="20pt"/>  | `Low Shelf`  | <img src="/images/pcommon/left.svg" width="20pt"/>   | `Left`           |
| <img src="/images/pcommon/lowpass.svg" width="20pt"/>   | `Low Pass`   | <img src="/images/pcommon/right.svg" width="20pt"/>  | `Right`          |
| <img src="/images/pcommon/highshelf.svg" width="20pt"/> | `High Shelf` | <img src="/images/pcommon/mid.svg" width="20pt"/>    | `Mid`            |
| <img src="/images/pcommon/highpass.svg" width="20pt"/>  | `High Pass`  | <img src="/images/pcommon/side.svg" width="20pt"/>   | `Side`           |
| <img src="/images/pcommon/notch.svg" width="20pt"/>     | `Notch`      |                                                           |                  |
| <img src="/images/pcommon/bandpass.svg" width="20pt"/>  | `Band Pass`  |                                                           |                  |
| <img src="/images/pcommon/tiltshelf.svg" width="20pt"/> | `Tilt Shelf` |                                                           |                  |
| <img src="/images/pcommon/flattilt.svg" width="20pt"/>  | `Flat Tilt`  |                                                           |                  |
| <img src="/images/pcommon/allpass.svg" width="20pt"/>   | `All Pass`   |                                                           |                  |
| <img src="/images/pcommon/flatgain.svg" width="20pt"/>  | `Flat Gain`  |                                                           |                  |

- <img src="/images/pcommon/bypass.svg" width="20pt"/>: Toggles band bypass.
- <img src="/images/pcommon/solo.svg" width="20pt"/>: Toggles band solo audition.
- <img src="/images/pcommon/trash.svg" width="20pt"/>: Turns off this band.

#### Right-click Panel

By default, hold `Alt/Option` and right-click a filter button to open its context menu. You can change this shortcut under [Control](#control).

___

**`Invert Gain`**

Reverses the sign of both the base gain and the target gain of the selected band.

___

**`Split L/R`**

Creates a pair of bands with the same settings, one for `Left` and one for `Right`. Both split commands require a stereo main input and a free band.

___

**`Split M/S`**

Creates a pair of bands with the same settings, one for `Mid` and one for `Side`.

___

**`Copy`**

Copies all selected bands’ settings to the clipboard, including dynamics, side-chain routing and pass scaling.

___

**`Paste`**

Creates bands from the copied settings until all bands have been pasted or no free slots remain.

___

#### Decibel Scale

You can choose the decibel scale of magnitude response curves (through a combobox at the top-right) and the decibel scale of the spectrum analyzer (through comboboxes on the right):

- Selects the decibel display range for the EQ response curve.
- Selects the upper decibel ceiling for the spectrum analyzer display.
- Selects the minimum decibel floor for the spectrum analyzer display.

#### Piano Roll

___

<p float="left">
  <img src="/images/pcommon/piano.svg" width="20pt"/>
</p>

Toggles visibility of the piano roll. Double-click a key to add a band at that note. Drag a band marker horizontally to snap its frequency to another note. While [EQ Match](#eq-match-panel) is open, the piano roll only displays notes and band positions.

___

## Bottom Panel

#### Left Panel

___

<p float="left">
  <img src="/images/pcommon/bypass.svg" width="20pt"/>
</p>

Toggles band bypass.

---

**Band Selection**

The arrows select the previous or next band in frequency order. You can step through bands at the same frequency, including split pairs.

___

**Filter Type**

Selects the filter type: `Peak`, `Low Shelf`, `Low Pass`, `High Shelf`, `High Pass`, `Notch`, `Band Pass`, `Tilt Shelf`, `Flat Tilt`, `All Pass`, and `Flat Gain`.

---

**Slope**

Selects the filter slope. A higher slope produces a steeper frequency response curve.

Choose 6, 12, 24, 36, 48, 72 or 96 dB/oct. `Peak`, `Notch` and `Band Pass` start at `12 dB/oct`. `Flat Tilt` and `Flat Gain` have no slope control.

---

**Stereo Modes**

Selects the stereo channel mode for this band. Choose `Stereo`, `Left`, `Right`, `Mid` or `Side`.

On a mono main input, <img src="/images/pcommon/mono.svg" width="20pt" alt="Mono"/> replaces the band and output channel selectors. Both bands of a saved L/R or M/S split process the full mono signal. Saved channel settings and automation take effect again when the input returns to stereo.

___

**`FREQ`**

Adjusts the center or cutoff frequency. For `Flat Tilt`, `FREQ` sets the pivot of the nearly straight tilt on the graph. The maximum frequency depends on the sample rate.

___

**`GAIN`**

Adjusts the base gain and dynamic target gain. Drag with the left mouse button to set the base gain. With [dynamics](#dynamic-filter) enabled, drag with the right button to set the target gain.

___

**`SCALE`**

For `Low Pass` and `High Pass`, `SCALE` takes the place of `GAIN`. Click the `SCALE` label to toggle pass scaling, then use the knob to adjust the magnitude scale from 0% to 100%. At 100% the filter applies its full roll-off. Lower values make the roll-off gentler without moving the cutoff.

Pass scaling is off by default. Deleting a band disables pass scaling and resets the value to 100%. The [output `SCALE`](#output-setting-panel) controls gain across bands separately.

___

**`Q`**

Adjusts the Q factor. A higher Q narrows the bandwidth. Q is unavailable at `6 dB/oct` and for `Flat Tilt` and `Flat Gain`.

___

<p float="left">
  <img src="/images/pcommon/dynamic.svg" width="20pt"/>
</p>

Toggles dynamic EQ behavior for this band. Dynamics are available for `Peak`, `Low Shelf`, `High Shelf`, `Tilt Shelf`, `Flat Tilt` and `Flat Gain`.

Turning dynamics off here resets the threshold controls, attack, release and extra detection settings. To compare the sound while keeping your settings, use the [dynamic bypass](#right-panel).

___

<p float="left">
  <img src="/images/pcommon/trash.svg" width="20pt" alt="Delete band"/>
</p>

Turns off this band and stops solo playback for the band or its side-chain.

___

#### Right Panel

Enable [dynamic EQ](#dynamic-filter) to show this panel. New bands use `Abs` and `Auto`. You can combine either reference with either mode.

___

<p float="left">
  <img src="/images/pcommon/bypass.svg" width="20pt" alt="Dynamic bypass"/>
</p>

Toggles dynamic processing bypass for this band. Bypass lets you hear the band at its base gain while keeping its dynamic settings.

___

**Threshold Reference**

Selects the level used for dynamic processing.

- `Abs` measures the filtered side-chain level in dBFS.
- `Rel` compares the filtered side-chain level with the full side-chain level in dB.

___

**Threshold Mode**

- `Manual` uses the saved threshold and knee width. The band remembers separate `Abs` and `Rel` thresholds and one manual knee width.
- `Auto` adjusts the threshold and knee width automatically to the side-chain signal. Both references share the same `Offset` and `Knee %` settings for this band.

Changing modes also changes the two controls above `Attack` and `Release`.

| Mode | Control | What it adjusts |
| --- | --- | --- |
| `Manual` | `Threshold` | Sets the threshold for the selected reference. The defaults are −40 dBFS for `Abs` and −10 dB for `Rel`. |
| `Manual` | `Knee` | Sets the knee width in dB. A wider knee makes the transition between base and target gain more gradual. |
| `Auto` | `Offset` | Shifts the automatic threshold by −12 to +12 dB. The default is 0 dB. Raise it to trigger less often or lower it to trigger more often. |
| `Auto` | `Knee %` | Scales the automatic knee width from 0% to 200%. The default of 100% keeps it unchanged. Lower values sharpen the transition and higher values soften it. |

___

**`Attack`**

Adjusts the attack time, roughly the time it takes the gain to move from base to target.

___

**`Release`**

Adjusts the release time, roughly the time it takes the gain to return from target to base.

___

<p float="left">
  <img src="/images/zlequalizer2/up_arrow.svg" width="20pt" alt="Extra dynamic detection settings"/>
</p>

Toggles extra dynamic detection settings.

- `Length` adjusts the RMS integration window for level detection. A length of 0 ms uses peak detection only.
- `Mix` blends peak and RMS level detection when `Length` is above 0 ms. At 0% it uses peak only and at 100% it uses RMS only.
- `Smooth` adjusts the smoothing applied to the dynamic envelope.

___

<p float="left">
  <img src="/images/zlequalizer2/link.svg" width="20pt" alt="Link side-chain filter"/>
</p>

Toggles linking the side-chain filter type, frequency and Q to this band. Enabling dynamics in the editor turns the link on. Editing the side-chain type, frequency or Q directly unlinks it. The slope and stereo mode stay independent.

___

**Side Stereo Mode**

Selects the side-chain stereo channel mode independently of the main filter. Enabling dynamics in the editor copies the band’s current stereo mode to the side-chain. You can then choose `Stereo`, `Left`, `Right`, `Mid` or `Side` to control which signal triggers the band.

The selector follows the side-chain input. A mono side-chain shows the mono icon, even on a stereo track. A stereo external side-chain still offers all five modes on a mono track.

___

**Side-chain Filter Type**

Selects which frequencies drive the detector. With the link on, the main filter determines the side-chain filter type.

| Side-chain type | Detects | Linked main filter |
| --- | --- | --- |
| `BP` (Band Pass) | A band around the center frequency | `Peak` |
| `LP` (Low Pass) | Frequencies below the cutoff | `Low Shelf` |
| `HP` (High Pass) | Frequencies above the cutoff | `High Shelf` |
| `AL` (Full range) | The full side-chain signal | `Tilt Shelf`, `Flat Tilt`, `Flat Gain` |

___

**Side-chain Filter Slope**

Selects the side-chain filter slope. `LP` and `HP` offer the same seven slopes as the main filter. `BP` starts at `12 dB/oct`. `AL` has no slope control.

___

**`FREQ`**

Adjusts the side-chain filter’s center or cutoff frequency.

___

**`Q`**

Adjusts the side-chain filter Q factor for `BP`.

___

## Output Setting Panel

___

**`SCALE`**

Adjusts the overall scale of all filters’ base and target gains. At 50%, a +6 dB boost becomes +3 dB and a −4 dB cut becomes −2 dB. The [pass scaling control](#left-panel) for low-pass and high-pass filters is independent.

___

**`GAIN`**

Adjusts the additional output gain.

___

<p float="left">
  <img src="/images/zlequalizer2/dline_s.svg" width="20pt"/>
</p>

Toggles Static Gain Compensation (SGC). SGC estimates the compensation from the filter settings. It is approximate and preserves the signal’s dynamics.

___

<p float="left">
  <img src="/images/zlequalizer2/dline_l.svg" width="20pt"/>
</p>

Toggles loudness gain matching. Enable it and play a representative passage to measure input and output loudness. Disable it to set Output Gain to the measured difference and turn off AGC. If the measurement is unavailable, Output Gain stays unchanged.

___

<p float="left">
  <img src="/images/zlequalizer2/dline_a.svg" width="20pt"/>
</p>

Toggles Auto Gain Compensation (AGC). AGC tracks the input and output levels and continuously adjusts the gain. It is more accurate over time but affects dynamics. When AGC is on, the signal passes through a hard clipper at 0 dBFS.

___

<p float="left">
  <img src="/images/zlequalizer2/phase.svg" width="20pt"/>
</p>

Toggles phase inversion of the output signal.

___

**Output Stereo Mode**

Selects the output channel mode. Use `Stereo` for the full signal or isolate `Left`, `Right`, `Mid` or `Side`. On a mono main input, the mono icon replaces this selector.

___

**`Lookahead`**

Adjusts the lookahead time for the side-chain signal.

> **Warning:** **Do not automate** `Lookahead`.

## Analyzer Setting Panel

___

**`Pre/Post/Side`**

- `Pre`: Toggles display of the input signal spectrum.
- `Post`: Toggles display of the output signal spectrum.
- `Side`: Toggles display of the side-chain signal spectrum.

___

**Decay Speed**

Selects the decay speed of the spectrum analyzer.

___

**Slope**

Selects the tilt slope of the spectrum analyzer.

- affects the spectrum display (not the actual signal)
- `0 dB/oct`: no tilting, white noise displays as a horizon line
- `3 dB/oct`: pink noise displays as a horizon line
- `4.5 dB/oct`: default value, which represents perceived loudness better

___

**Smoothing**

- Selects the frequency smoothing width of the spectrum analyzer.
- Selects the frequency smoothing mode.
  - `OCT`: constant fractional-octave smoothing.
  - `ERB`: equivalent rectangular bandwidth smoothing.

---

<p float="left">
  <img src="/images/pcommon/freeze.svg" width="20pt"/>
</p>

Toggles spectrum freezing. Hold the pointer still over the analyzer to freeze the spectrum and move it to resume. With this feature enabled, tap `Shift` over the analyzer to lock the freeze while moving the pointer. Tap `Shift` again to unlock it.

___

**FFT Analyzer Stereo Placement**

Selects the stereo channel mode displayed by the spectrum analyzer.

| Icon                                                      | Stereo Placement |
| --------------------------------------------------------- | ---------------- |
| <img src="/images/pcommon/stereo.svg" width="20pt"/> | `Stereo`         |
| <img src="/images/pcommon/left.svg" width="20pt"/>   | `Left`           |
| <img src="/images/pcommon/right.svg" width="20pt"/>  | `Right`          |
| <img src="/images/pcommon/mid.svg" width="20pt"/>    | `Mid`            |
| <img src="/images/pcommon/side.svg" width="20pt"/>   | `Side`           |

___

<p float="left">
  <img src="/images/pcommon/collision.svg" width="20pt"/>
</p>

Toggles frequency collision detection.

___

**`Strength`**

Adjusts the collision detection strength.

___

<p float="left">
  <img src="/images/pcommon/dline_123.svg" width="20pt"/>
</p>

Toggles visibility of the numeric value readout. Point at the graph to see frequency and gain, or at a piano key to see frequency and note name.

___

<p float="left">
  <img src="/images/pcommon/dline_meter.svg" width="20pt"/>
</p>

Toggles visibility of the level meter panel, which shows input and output peaks.

___

## EQ Match Panel

> **Close EQ Match before changing the sample rate.** This includes changing the project sample rate or enabling oversampling for the plugin in your DAW.

#### EQ Match Steps

1. Open EQ Match and play a representative passage. The main input is always the source.
2. Choose a target. The default is `Balanced`. For `Side`, play the reference through the side-chain as well.
3. Wait for the `Difference` curve to appear and settle. Drawing and fitting become available after at least four seconds of non-silent main input. `Side` also requires a signal on the side-chain.
4. Adjust the curve with `Shift`, `Scale` and `Tilt`, or draw changes directly. Choose a gain limit.
5. Click <img src="/images/zlequalizer2/start.svg" width="16pt" alt="Start"/> to fit the bands. **Starting a fit replaces all existing bands.** Once the fit is complete, listen to the result and adjust the band count.

Close the panel to keep the fitted bands. EQ Match remembers your control settings while the plugin window stays open, but starts a fresh analysis when you reopen the panel. Minimizing the plugin window closes EQ Match.

#### EQ Match Analyzer

The legend identifies three curves.

- `Source` shows the average spectrum of the main input.
- `Target` shows the selected reference spectrum.
- `Difference` shows the correction needed to bring the source closer to the target. Above 0 dB means a boost and below 0 dB means a cut.

With drawing enabled, you can edit all or part of the difference curve.

| Gesture | Effect |
| --- | --- |
| Left-drag | Draw a correction over the selected frequencies. |
| Right-drag | Remove your edits in that range to restore the calculated curve. |
| `Shift` + left-drag | Set the correction to 0 dB in that range. |
| Double-click | Clear all drawn edits and keep the learned curves. |

#### EQ Match Control

___

<p float="left">
  <img src="/images/pcommon/save.svg" width="20pt" alt="Save target"/>
</p>

Saves the target curve to a CSV preset file.

___

<p float="left">
  <img src="/images/zlequalizer2/draw.svg" width="20pt" alt="Draw"/>
</p>

Toggles manual drawing on the difference curve. Turn drawing off to see the calculated curve and back on to restore your edits.

___

**Target Signal**

Selects the target curve source.

- `Side` learns the target curve from the side-chain signal.
- `Preset` loads a target curve from a CSV preset file.
- `Flat` sets the target to a flat line.
- `Balanced` selects the built-in balanced curve (default).
- `Natural` selects the built-in natural curve.

___

**`Shift`**

Adjusts the vertical offset of the difference curve from −30 to +30 dB.

___

**`Scale`**

Adjusts the vertical scale of the difference curve. At 1 the full difference is used. At 0.5 the deviations from the average are halved.

___

**`Tilt`**

Adjusts the tilt slope of the difference curve from −4.5 to +4.5 dB/oct.

___

**`Limit`**

Selects the maximum boost or cut used for fitting. Choose `6 dB`, `12 dB` (default), `30 dB` or `Inf` for no limit.

___

<p float="left">
  <img src="/images/zlequalizer2/start.svg" width="20pt" alt="Start fitting"/>
</p>

Starts fitting EQ bands to the difference curve. **This clears all existing bands.**

___

<p float="left">
  <img src="/images/zlequalizer2/reset.svg" width="20pt" alt="Reset"/>
</p>

Resets EQ matching. It clears the fitted bands, drawn curves and learned curves, then restarts learning.

___

**Number of Bands**

Adjusts the number of EQ bands used for fitting. The slider appears after fitting and starts at the suggested count. Each count has its own fit, so the frequencies, gains and Q values can all change when you move the slider.

___

## UI Setting Panel

Click the logo to open UI settings. Use <img src="/images/pcommon/save.svg" width="16pt" alt="Save"/> to save changes to the current tab. Reopen the plugin window to apply changes to the value display and tooltip language.

#### Color

You can adjust the color by clicking on the left color block and change the transparency by dragging the right slider.

**`Text Color`**

**`Background Color`**

For better accessibility, please set Text/Background to colors with high contrast.

**`Shadow Color`**

**`Glow Color`**

**`Pre Color`**

**`Post Color`**

**`Side Color`**

**`Collision Color`**

**`Grid Color`**

**`Color Map 1`**

- The color map of the curves of each single filter.

**`Color Map 2`**

- The color map of the curves of Stereo/Left/Right/Mid/Side.

#### Control

**`Wheel Sensitivity`**

- `Rough`: mouse-wheel sensitivity when `Shift` is not pressed
- `Fine`: mouse-wheel sensitivity when `Shift` is pressed
- `Menu`: mouse-wheel sensitivity when adjust combobox items
- `Reverse`: whether to reverse the direction of mouse-wheel when `Shift` is pressed

**`Slider Sensitivity` and `Dragger Sensitivity`**

Adjust dragging sensitivity separately for sliders and for filter buttons on the graph. `Rough` applies to normal dragging and `Fine` applies while holding `Shift`.

**`Rotary Slider Style`**

- `Circular`: A rotary control that you move by dragging the mouse in a circular motion, like a knob
- `Horizontal`: A rotary control that you move by dragging the mouse left-to-right
- `Vertical`: A rotary control that you move by dragging the mouse up-and-down
- `Horiz + Vert`: A rotary control that you move by dragging the mouse up-and-down or left-to-right

**`Slider Double Click`**

Choose whether double-clicking a slider opens the value editor (`Open Editor`, default) or resets the value (`Return Default`). Hold `Ctrl/Command` while double-clicking for the other action.

**Filter button shortcuts**

Choose a mouse action and optional modifier key for `Enter Solo`, `Exit Solo`, `Context Menu`, `Toggle Dynamic`, `Toggle Bypass` and `Delete Band`. See [UI Controls](#ui-controls) for the defaults.

#### Other

**`UI Style`**

Choose `Flat` (default) for flat sliders or `Soft` for shaded sliders. The [rotary slider style](#control) controls how you drag a knob.

**`Value Style`**

Choose `Compact` (default) for shorter numeric readouts or `Normal` to show more decimal places. This setting only changes how values are displayed.

**`Refresh Rate`**

In general, 30 Hz is enough for an equalizer plugin.

For a better analyzer display, set this to 1/n of your monitor refresh rate. For example,
- If your monitor refresh rate is 120 Hz, set it to 120 Hz, 60 Hz (1/2), or 30 (1/4) Hz. DO NOT set it to 90 Hz.
- If your monitor refresh rate is 90 Hz, set it to 90 Hz or 30 Hz (1/3). DO NOT set it to 60 Hz.

**`FFT Quality`**

- `Normal`: normal quality for FFT analyzer
- `High`: high quality for FFT analyzer (consumes more CPU when UI is open)

**`FFT`**

- `Tilt`: the extra tilting slope of the FFT
- `Speed`: the extra decay speed of the FFT

**`Combobox Alignment`**

- `Left`: combobox items are left-aligned
- `Center`: combobox items are center-aligned
- `Right`: combobox items are right-aligned

**`Curve Thickness`**

Control the thickness of the curve of each band & each stereo mode.

**`Tooltip`**

Choose the tooltip language. It will take effect when the plugin window is reopened.

**`UI Scaling`**

Choose the font size mode.

- `Scale` adjusts the font size with the window size. The scale ranges from 0.5 to 0.9 and defaults to 0.9.
- `Static`: the font size is fixed. Control the actual font size.

**`Curve dB Scale`**

- `Min`: minimum decibel scale of magnitude response curves
- `Default`: default decibel scale of magnitude response curves
- `Max`: maximum decibel scale of magnitude response curves

**`Window Size Fix`**

Choose whether to turn on Window Size Fix.

- `Off`: plugin window size adjustment will be stored
- `On`: plugin window size adjustment will NOT be stored

___

## Preset Manager Panel

The preset manager panel let you manage(save/group/delete) presets.

___

**`Search Presets`**

Input a preset name and search it.

___

**`New Group`**

Input a new group name and press `Enter` to save it.

___

**`New Preset`**

Input a new preset name and press `Enter` to save it.

___

<p float="left">
  <img src="/images/pcommon/trash.svg" width="20pt"/>
</p>

- Deletes the selected preset group (along with all presets in the group).
- Deletes the selected preset.

___

<p float="left">
  <img src="/images/pcommon/folder_open.svg" width="20pt"/>
</p>

Opens the presets folder in the system file manager.

___

<p float="left">
  <img src="/images/pcommon/close.svg" width="20pt"/>
</p>

Closes the preset browser.

___

## UI Controls

Generally, you can enable fine-adjustment with `Shift` and enable special adjustment with `Ctrl/Command`. If the direction of the mouse wheel is reversed when `Shift` is pressed, you can reverse it again (in the UI Setting Panel) to put it back to normal.

**Sliders**

- You can enable fine-adjustment with `Shift` when using the mouse to drag / the mouse wheel to adjust sliders.
- You can use the left/right mouse button to control the first/second value when there are two values on the slider.

**Filter Buttons**

- You can drag a button to change the frequency/gain value.
- Scroll to adjust `Q`, or hold `Ctrl/Command` and scroll to change the slope. Both shortcuts also work while dragging a band on the response curve.
- You can enable fine-adjustment with `Shift` when using the mouse to drag a button.
- You can drag with the left mouse button + `Ctrl/Command` down while fixing the frequency.
- You can drag with the right mouse button + `Ctrl/Command` down while fixing the gain.
- Hold the right mouse button to solo a band or its side-chain. Drag vertically to adjust solo gain. Release to end solo and reset the audition gain.
- `Ctrl/Command` + double-click toggles dynamic EQ.
- `Alt/Option` + right-click opens the [context menu](#right-click-panel).
- `Alt/Option` + click toggles band bypass. `Alt/Option` + right double-click deletes the band.

**Combobox**

- You can use the mouse wheel to change the selected item.

**Window Size**

- You can drag a dragger at the bottom-right corner to adjust plugin window size.

## Filter Structure

#### `Minimum Phase`

This is the **standard, classic digital EQ sound**. It's the most common filter type.

* **Best For:** General EQ tasks.
* **Pros:** Gentle 6 dB and 12 dB/oct slopes cause very little phase shift, making it safe to blend with your original signal (low risk of cancellation).
* **Cons:** Aggressive automation of frequency or gain can sometimes cause audible clicks or instability.
#### `State Variable`

This structure is common in **synth filters and crossovers**. Its stability makes it a good choice for creative effects and rapid automation. It uses slightly more CPU and introduces a large phase shift. Rapid changes to frequency or gain can still cause audible artifacts.

#### `Parallel`

This mode processes `Low Shelf` and `High Shelf` bands up to 12 dB/oct and `Peak` bands up to 24 dB/oct in parallel. It works well for efficient, natural dynamic EQ. When bands overlap, their combined response can differ from the displayed curve.

#### `Matched Phase`

This mode adds a special process to the `Minimum Phase` filters to **mimic analog prototype** magnitude & phase response.

* **Best For:** Getting an **analog** phase and magnitude response.
* **Latency:** Adds about 11 ms.
* **Cons**: Dynamic filters stay in `Minimum Phase`.

> **Warning:** **Do not automate** filter parameters in this mode.

#### `Mixed Phase`

This mode adds a special process to the `Minimum Phase` filters to **mimic analog prototype** magnitude response and clean up high-end phase.

* **Best For:** Getting an **analog** magnitude response without the high-end phase shift (above 5 kHz).
* **Latency:** Adds about 21 ms.
* **Cons**: Dynamic filters stay in `Minimum Phase`.

> **Warning:** **Do not automate** filter parameters in this mode.

#### `Zero Phase`

This mode provides **almost zero phase response**.

* **Best For:** Surgical mastering tasks where preserving phase relationships is critical.
* **Pros:** No phase distortion at all for mid/high frequencies (above 200 Hz).
* **Cons:** Adds a **very high latency** of about 171 ms. May cause audible pre-ringing. Dynamic filters stay in `Minimum Phase`.

> **Warning:** **Do not automate** filter parameters in this mode.


## Dynamic Filter

#### How the Dynamic Filter Works

The main filter changes the sound. The side-chain filter selects what the band listens to. As the detected level rises, the gain moves from the **base gain** toward the **target gain**. As the level falls, the gain returns toward the base. `Attack` and `Release` control how quickly it moves in each direction.

For example, to tame a harsh vocal, create a `Peak` band at the problem frequency. Enable dynamics and set the base gain to 0 dB and the target to −4 dB. The linked `BP` side-chain listens to that frequency range. The band cuts up to 4 dB when the range gets loud. Set a target above the base gain to boost instead.

When you enable dynamics near 0 dB, the initial target is below the base gain. You can change it by right-dragging `GAIN`.

#### Choosing a Threshold Reference

Use `Abs` when the actual level matters. Use `Rel` when you want the band to react to the prominence of a frequency range even as the overall level changes.

For example, if the filtered side-chain measures −30 dBFS and the full side-chain measures −20 dBFS, the relative level is −10 dB. If both rise by 6 dB, the relative level stays at −10 dB while the absolute level rises to −24 dBFS.

#### Setting the Threshold and Knee

In `Manual` mode the threshold sits at the center of the transition. With `Abs` selected, try `Threshold` at −30 dBFS and `Knee` at 4 dB.

- Below −34 dBFS, the gain returns toward the base.
- Between −34 and −26 dBFS, progressively more of the gain change applies.
- Above −26 dBFS, the gain moves toward the target.

In `Auto` mode the plugin continuously learns the threshold and knee width from the side-chain, ignoring silence. Start with `Offset` at 0 dB and `Knee %` at 100%. If the band reacts too often, raise `Offset`. If the change sounds abrupt, increase `Knee %`.

Switching back to `Manual` recalls your saved values. Returning to `Auto` or changing the reference restarts learning.

#### Triggering a Band from Another Channel

To reduce the `Mid` signal when the `Side` signal gets loud, set the main band to `Mid`, enable dynamics, then set [Side Stereo Mode](#right-panel) to `Side`. Choose a target gain below the base. You can keep the side-chain filter linked while using different channels for detection and processing.
