# COSMIC Applets

## Battery time remaining on the panel

This branch adds an opt-in display mode to the stock **Power & Battery**
applet, based on COSMIC Epoch 1.11.0. It shows the estimated time until empty
(for example, `7:12` for 7 hours and 12 minutes) when running on battery.
If the estimate is unavailable or the computer is plugged in, it shows the
percentage instead. The popup is unchanged.

### Build and try it

With Rust and the [COSMIC build dependencies][build-dependencies] installed, run
this from the root of the checkout:

```sh
cargo build --locked --release -p cosmic-applet-battery
```

To try it without replacing your distro's package, run the following from the
same directory in a terminal inside COSMIC. This assumes the panel looks in
`~/.local/bin` before `/usr/bin` (as on the tested Fedora setup).

```sh
config="${XDG_CONFIG_HOME:-$HOME/.config}/cosmic/com.system76.CosmicAppletBattery/v1"
binary="$PWD/target/release/cosmic-applet-battery"
link="$HOME/.local/bin/cosmic-applet-battery"

test -x "$binary" &&
  mkdir -p "$config" "$HOME/.local/bin" &&
  ln -sT -- "$binary" "$link" &&
  printf 'true\n' > "$config/show_time_remaining" &&
  pkill -TERM -u "$(id -u)" -x cosmic-panel
```

The panel and dock may disappear briefly while COSMIC restarts them. If the
applet isn't already on the panel, add **Power & Battery** in COSMIC Settings.
If the symlink already points to this build, you only need to restart the panel
after rebuilding.

Set `show_time_remaining` to `false` to return to the original label behavior
without removing the build. To switch back to the packaged applet, remove the
symlink created above and restart the panel:

```sh
link="$HOME/.local/bin/cosmic-applet-battery"
test -L "$link" && unlink "$link" &&
  pkill -TERM -u "$(id -u)" -x cosmic-panel
```

[build-dependencies]: https://github.com/pop-os/cosmic-epoch#setup-on-distributions-without-packaging-of-cosmic-components
