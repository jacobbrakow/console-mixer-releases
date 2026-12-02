# Console Mixer for LUNA

Console Mixer is a dedicated mixer window for LUNA with UAD SSL E Channel Strip and SSL G Bus Compressor controls, Layers, Rows, and Console views, plus API and Neve summing controls.

Requires LUNA 3.1.2 or later. The corresponding plugins and summing extensions must be available in LUNA to use their controls.

The mixer supports bus spill, track reordering, and saved layouts. See [Releases](https://github.com/jacobbrakow/console-mixer-releases/releases) for changes in each version.

## Fader layers

Choose **DAW Fader** for the LUNA channel level. **SSL Fader** uses SSL styling across the mixer. Where an SSL E Channel Strip is loaded, its fader and meter follow the plug-in. Other tracks and buses keep their LUNA level and meters.

## New in 1.1.2

Swipe across matching mixer switches, switch views without losing your scroll position, and use the new 80% and 85% zoom settings or optional dark SSL bus faders. See the [1.1.2 release notes](https://github.com/jacobbrakow/console-mixer-releases/releases/tag/v1.1.2) for details.

## Install

1. Download the `.lunaaddon` from [the latest release](https://github.com/jacobbrakow/console-mixer-releases/releases/latest).
2. Double-click the file to install it in LUNA.
3. Open a session and choose **Add Ons → Windows → Console Mixer**.

## License

Starting with v1.0.2, the installer includes the Universal Audio LUNA Builder SDK’s Apache 2.0 license and notice in `vendor/LICENSE` and `vendor/NOTICE`.
