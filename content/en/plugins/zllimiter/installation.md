---
title: Installation
description: How to install ZL Limiter
weight: 1
---
## Introduction Video

{{< youtube "Lego37TvBmA" >}}

## Installation

{{% include file="download-intro" repo="ZL-Audio/ZLLimiter" %}}

{{< installers repo="ZL-Audio/ZLLimiter" plugin="ZL.Limiter" version="0.1.1" >}}

{{% include file="plugin-license" repo="ZL-Audio/ZLLimiter" plugin="ZL Limiter" %}}

AGPLv3 Section 9 *Acceptance Not Required for Having Copies*:

{{% include "agpl-acceptance" %}}

{{% include "vst3" %}}

## Nightly Release

{{% include file="nightly-release" repo="ZL-Audio/ZLLimiter" intro="Available" %}}

## Changelog

### 0.1.1

#### BREAKING CHANGES

- add a new slider style and a new value display style
  - the new styles become default; you can still switch to the old styles via UI Settings - `Other`

#### Bug Fixes

- fix latency reporting when restoring state while playback is stopped
- fix processing audio blocks larger than the host-reported block size
- fix `Static` font size range and slider updates in UI Settings
- fix initial meter display and provisional `LRA` state after resetting loudness

#### New Features

- add keyboard navigation and screen reader accessibility support
  - enabled on macOS and Windows in nightly builds and custom builds (`ZL_ACCESSIBILITY=ON`); disabled in tagged releases and on Linux

#### Improvements

- improve DSP performance
- improve GUI performance
- reduce memory usage significantly
- improve oversampling filter accuracy and stopband rejection

#### Others

- disable `Stereo Delta` control on mono inputs
  - saved settings and automation are preserved and resume in stereo
- use a plugin-specific bundle ID on macOS

### 0.1.0

#### Bug Fixes

- fix gain value dragging issue
- fix bypass button display
- fix UI setting reset button
- fix several color gradient display

#### New Features

- add dithering options
- add output ceiling display
- add reduction curve/meter dimming when bypass
