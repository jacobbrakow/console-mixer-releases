# Console Mixer for LUNA

Console Mixer is a dedicated mixer window for LUNA with UAD SSL E Channel Strip and SSL G Bus Compressor controls, Layers and Rows layouts, and API and Neve summing views.

Requires LUNA 3.1.2 or later. The corresponding plugins and summing extensions must be available in LUNA to use their controls.

The mixer supports bus spill, track reordering, and saved layouts. See [Releases](https://github.com/jacobbrakow/console-mixer-releases/releases) for changes in each version.

## New in 1.1.0

- **Console view** stacks the SSL E Channel Strip’s IN, DYN, and EQ sections vertically so you can see the whole strip at once. Layers and Rows are still available.
- **Fader Layer** lets you switch between **DAW Fader** for the LUNA channel level and **SSL Fader** for plug-in output trim and metering. Each control keeps its own setting when you switch layers.

## Install

1. Download the `.lunaaddon` from [the latest release](https://github.com/jacobbrakow/console-mixer-releases/releases/latest).
2. Double-click the file to install it in LUNA.
3. Open a session and choose **Add Ons → Windows → Console Mixer**.

## License

Starting with v1.0.2, the installer includes the Universal Audio LUNA Builder SDK’s Apache 2.0 license and notice in `vendor/LICENSE` and `vendor/NOTICE`.
