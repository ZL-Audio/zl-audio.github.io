---
title: Installation
description: How to install ZL Equalizer 2
weight: 1
---

## Introduction Video

{{< youtube "bC-mBDumzvU" >}}

## Installation

{{% include file="download-intro" repo="ZL-Audio/ZLEqualizer" %}}

{{< installers repo="ZL-Audio/ZLEqualizer" plugin="ZL.Equalizer.2" version="1.4.2" >}}

{{% include "installation-help" %}}

{{% include file="plugin-license" repo="ZL-Audio/ZLEqualizer" plugin="ZL Equalizer" %}}

AGPLv3 Section 9 *Acceptance Not Required for Having Copies*:

{{% include "agpl-acceptance" %}}

{{% include "vst3" %}}

## Nightly Release

{{% include file="nightly-release" repo="ZL-Audio/ZLEqualizer" %}}

## Changelog

### 1.5.0

#### BREAKING CHANGES

- split dynamic threshold controls into `Abs`/`Rel` and `Manual`/`Auto`
  - new bands default to `Abs` and `Auto`
  - `Manual` recalls separate `Abs` and `Rel` thresholds and the saved knee width
  - `Auto` adjusts the threshold and knee width from the side-chain signal, with a shared ±12 dB `Offset` and `Knee %` scaling (0% to 200%, default 100%)
  - older presets and automation for the previous threshold controls need to be reconfigured
- replace `Side Swap` with an independent per-band `Side Stereo Mode`
  - enabling dynamics in the editor copies the band's current stereo mode to the side-chain
  - older sessions, presets, and copied bands default to `Stereo` for the side-chain
  - automation targeting `Side Swap` needs to be remapped to `Side Stereo Mode`
- disable stereo channel selection on mono inputs
  - show a mono icon instead of channel selectors for mono inputs; saved settings and automation resume in stereo
  - on mono tracks, both bands of a saved L/R or M/S split now process the full signal
- adjust the de-cramping algorithm to match analog prototypes more closely
  - most filter structures change slightly; `Parallel` changes significantly
- improve `Flat Tilt` accuracy to match a straight line more closely
  - its response changes slightly at low and high frequencies
- improve `EQ Match` process
  - `EQ Match` becomes much faster; changing the band count now introduces more changes
  - `EQ Match` now remembers settings while the editor stays open
  - `EQ Match` now provides a reset button
- add a new slider style and a new value display style
  - the new styles become default; you can still switch to the old styles via UI Settings - `Other`
- limit the maximum UI font scale to 0.9 to fit the wider dynamic panel

#### Bug Fixes

- fix stereo side-chain solo on mono tracks
- fix silence affecting automatic dynamic thresholds
- fix adjusting `Q` and `Slope` with the mouse wheel while dragging on the response curve
- fix `Parallel` filter structure processing inactive channels

#### New Features

- add pass scale (`SCALE`) control for `Low Pass` and `High Pass` filters

#### Improvements

- improve DSP performance
- improve GUI performance
- reduce memory usage significantly
- update and expand multilingual tooltips

#### Others

- adjust filter type popup icon alignment in the floating band panel
- adjust default dynamic target gain direction for near-zero gain bands

### 1.4.2

#### Bug Fixes

- fix resetting `Control` and `Other` UI settings
- fix potential crashes when closing the plugin window with the color picker open
- fix automatically keyboard focus grabbing
- fix incorrect display of slider values near zero
- fix incorrect dynamic filter behavior after sample-rate changes

#### New Features

- add a piano roll with note snapping and double-click band creation
- add optional frequency, gain, and note readouts
- add input/output peak meters
- add output channel selection: `Stereo`, `Left`, `Right`, `Mid`, and `Side`
- add a `Shift` shortcut to lock/unlock FFT freeze when freeze mode is enabled

#### Improvements

- improve dynamic filter and automated filter performance
- improve FFT performance and display stability
- improve automatic FFT freeze behavior

#### Others

- raise the minimum supported macOS version to macOS 12

### 1.4.1

#### Bug Fixes

- fix Linux combobox & text editor interaction issue

#### New Features

- add customized combobox alignment
- add customized FFT quality

#### Others

- change the default FFT quality to `Normal` to prevent lags

### 1.4.0

#### BREAKING CHANGES

- fix incorrect default/link side-filter type for `Tilt Shelf` and `Flat Tilt`
- fix incorrect fresh rate reported by internal refresh handler
  - you may notice the FFT analyzer decays in a different speed after the fix
  - you may need to re-adjust FFT `Speed` in UI settings

#### Bug Fixes

- fix preset folder permission issue on macOS
- fix floating window position when dynamic is ON
- fix solo shortcuts regarding right-click

#### New Features

- add `Flat Gain` filter type
- add gain adjustment during solo
  - to fix the gain as zero, press `Ctrl/Command` during right-click dragging
- add FFT decibel scale maximum selection

#### Others

- change filter close button to trash icon
- improve FFT analyzer precision

### 1.3.1

#### Bug Fixes

- fix unresponsive Linux UI
- fix incorrect threshold for relative-on dynamic
- fix external side-chain button may not get updated display
- fix potential race condition for FFT collision colour
- fix potential redundant value notification of sliders/buttons/comboboxes
- fix potential lagging caused by UI resizing

#### New Features

- add built-in preset manager (very early stage)

#### Others

- adjust UI setting panel
    - remove import/export functions
    - add reveal folder button
- adjust combobox UI

### 1.3.0

#### BREAKING CHANGES

- raise the upper limit for the modulation speed of filter frequency
- change the `State Variable` filter structure (proposed by Yuriy Ivantsov)
  - now `State Variable` filters will have identical magnitude & phase response compared to `Minimum Phase`, but different modulation/dynamic behaviour
- change the latency introduced by `Matched Phase`/`Mixed Phase`/`Zero Phase`
  - now they will introduce a constant latency, regardless of whether L/R/M/S are used
  - the response stays the same, the performance gets further improved
- change several keyboard shortcuts
  - now you can adjust the keyboard shortcuts for different actions in `Control` setting panel
  - now the default shortcut for solo status is `Right Click`
  - now the default shortcut for Right-click Panel is `Right Click` + `Alt/Option`

#### Bug Fixes

- fix fir correction at Nyquist for cascading filters
- fix potential crash for double-precision mono side-chain
- fix incorrect threshold for relative-on & learning-off dynamic
- fix incorrect RMS dynamic after reset or sample-rate changes
- fix phase-flip getting applied during global bypass
- fix inconsistent high-order peak during static/dynamic
- fix incorrect match FFT interpolation
- fix suboptimal match FFT optimization process
- fix slider value editor display

#### Others

- relax window size ratio constraints
- support sample rate down to 10kHz

### 1.2.2

#### New Features

- add support for filter with frequency beyond the Nyquist (now frequency can go up to 30 kHz under sample rate 44.1/48 kHz)
- add `All Pass` filter type
- add analyzer smoothing choice
- add combobox mouse-wheel control
- add EQ curve dB scale settings (see UI settings)
- add mousewheel control to gain and scale label
- add EQ match dB limit choice
- add two EQ match built-in target curves `Balanced` and `Natural`

#### Bug Fixes

- fix static gain compensation value display
- fix incorrect loudness matching results
- fix potential audio glitches after EQ match
- fix potential crash caused by dynamic `Flat Tilt`

#### Others

- allow frequency note to be entered as lower case

### 1.2.1

#### New Features

- add `Flat Tilt` filter type

#### Bug Fixes

- fix the missing FFT frozen feature
- fix collision detection on Windows

#### Improvements

- improve DSP performance (slightly)
- improve spectrum display

### 1.2.0

#### BREAKING CHANGES

- change filter de-cramping method (proposed by Yuriy Ivantsov)
  - the filter of which cutoff freq is near the Nyquist will have slightly different response

#### Bug Fixes

- fix dynamic filter might fail to update gain after dynamic is turned off
- fix mouse dragging sensitivity of several sliders

#### Improvements

- improve DSP performance
- improve GUI performance

### 1.1.1

#### Bug Fixes

- fix grammar mistakes in tooltips
- fix external side-chain configuration for Maschine

#### Improvements

- improve dynamic EQ efficiency
- improve GUI performance

#### Others

- add LV2 tags
- adjust some pop-up panel background
- change to Windows MSI installer

### 1.1.0

#### BREAKING CHANGES

- fix incorrect stereo dynamic handling
	- This fix will correct the previous incorrect stereo dynamic behavior. Please finish your current mixing session before updating if dynamic behavior is used.

#### New Features

- add extra dynamic parameters: RMS `Length`, RMS `Mix` and `Smooth`
- add FFT analyzer stereo mode

#### Bug Fixes and Improvements

- fix incorrect parallel bypass behavior
- fix floating window overlapping issue
- fix displayed values when they are close to zero
- fix incorrect copy/paste filters from ZL Compressor

### 1.0.3

#### Bug Fixes and Improvements

- fix plugin crashes when it does not have UI preset folder permission
- fix incorrect low/high shelf gain when added by double-clicking

### 1.0.2

#### Bug Fixes and Improvements

- improve EQ match stability

### 1.0.1

Compared with ZL Equalizer 0.6.2:

#### New Features

- add more side-chain filters controls (filter type & filer slope)
- add right-click panel
- add more controls to the floating window
- add more shortcuts
- add UI scaling control
- add EQ Match drawing control

#### Bug Fixes

- fix wrong octave notes
- fix incorrect solo display
- fix incorrect parallel processing in mid/side

#### Improvements

- improve `Matched Phase` and `Mixed Phase` performance
- improve general DSP performance
- improve dynamic processing
- improve FFT analyzer display
- improve EQ Match fitting speed

#### Others

- increase frequency maximum value when the sample rate > 44.1 kHz
- remove `RMS` & `Smooth` from dynamic parameters
- remove `Zero Latency` as dynamic won't require extra 1ms latency
- remove `High Quality` as dynamic always stays in high quality
- remove EQ Match `Weight` & fitting algorithm control
- support VST3 parameter context menu
	- In hosts that support this feature, if you right-click on some sliders, a native parameter menu will pop up.
- support VST3/AAX parameter index
	- In hosts that support this feature, hosts can map screen locations to parameters, e.g., Cubase "AI Knob".