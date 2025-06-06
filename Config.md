# Configuration
The Configuration of Melodex is through the TOML dataformat.  
To override global configuration parameters, create a config.toml file located in your config directory:  
>Linux based, Mac, BSD: ~/.config/melodex/config.toml

## Configuration Reference

### [general] Section

| Key              | Description                                      | Type   | Default            |
| ---------------- | ------------------------------------------------ | ------ | ------------------ |
| user             | The System User                                  | string | $USER              |
| default_playlist | The Default Playlist that gets shown             | string | "example_playlist" |
| default_volume   | The Default Volume that the Player uses at start | string | "100%"             |

### [playlist] Section

| Key       | Description                       | Type     | Default                                                         |
| --------- | --------------------------------- | -------- | --------------------------------------------------------------- |
| playlists | The Array of selectable Playlists | String[] | ["example_playlist1", "example_playlist2", "example_playlist3"] |

### [design] Section

| Key        | Description          | Type   | Default   |
| ---------- | -------------------- | ------ | --------- |
| border     | The Border Color     | string | "FFFFFF"  |
| foreground | The Foreground Color | string | "#000000" |
| background | The Background Color | string | "#000000" |
