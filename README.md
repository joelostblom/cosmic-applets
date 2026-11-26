# COSMIC Applets

## Battery time remaining on the panel

This branch adds an opt-in display mode to the stock **Power & Battery**
applet, based on COSMIC Epoch 1.11.0. It shows the estimated time until empty
(for example, `7:12` for 7 hours and 12 minutes) when running on battery.
If the estimate is unavailable or the computer is plugged in, it shows the
percentage instead. The popup is unchanged.

### Build and try it

From the root of the checkout, run `pixi run build` to compile without changing
your desktop. To build and try it, run this in a terminal inside COSMIC:

```sh
pixi run try-local
```

This links the release binary into `~/.local/bin`, enables `show_time_remaining`,
and restarts the panel. It doesn't replace the distro package or overwrite a
link to another checkout. It assumes the panel looks in `~/.local/bin` before
`/usr/bin` (as on the tested Fedora setup).

The panel and dock may disappear briefly while COSMIC restarts them. If the
applet isn't already on the panel, add **Power & Battery** in COSMIC Settings.

To keep the build but return to the original label, set
`cosmic/com.system76.CosmicAppletBattery/v1/show_time_remaining` to `false`
under `$XDG_CONFIG_HOME` (default: `~/.config`). To switch back to the packaged
applet instead:

```sh
pixi run restore-local
```

This removes only this checkout's symlink and restarts the panel. It leaves the
saved display preference alone.
