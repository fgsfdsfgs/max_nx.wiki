The config file is located at `/switch/maxpayne/config.txt`. It is created when you first launch the game and allows you to tweak some internal settings.

| Variable              | Default | Possible&nbsp;values | Description                                                                                                         |
|-----------------------|---------|----------------------|---------------------------------------------------------------------------------------------------------------------|
| `screen_width`        | `-1`    | `-1 - 1920`          | This and `screen_height` set the screen resolution to use. If either of them is set to `-1`, the game will automatically go into 1080p if started when docked. |
| `screen_height`       | `-1`    | `-1 - 1080`          | See `screen_width`.                                                                                                 |
| `use_bloom`           | `0`     | `0` or `1`           | Enable bloom.                                                                                                       |
| `trilinear_filter`    | `0`     | `0` or `1`           | Force trilinear filtering on textures with mipmaps. Makes far away textures look smoother.                          |
| `disable_mipmaps`     | `0`     | `0` or `1`           | Force-disable mipmapping. Saves memory and loading times at the cost of making far away textures look grainy.       |
| `language`            | `0`     | `0` - `6`            | Which language to use. Requires the language files for this language to be present. See language table below. You can also change the language in-game. |
| `crouch_toggle`       | `1`     | `0` or `1`           | Whether crouch should "stick" or not.                                                                               |
| `character_shadows`   | `1`     | `0 - 2`              | Type of shadows to render. `0` means none, `1` means single blob, `2` means two blobs (one for each foot)           |
| `decal_limit`         | `0.5`   | `0.00 - 1.00`        | Active decal (bullet holes, blood, etc) limit multiplier.                                                           |
| `debris_limit`        | `1.0`   | `0.00 - 1.00`        | Active debris (bullet casings, empty mags) limit multiplier.                                                        |
| `show_weapon_menu`    | `0`     | `0` or `1`           | Enable on-screen weapon menu (the arrow at the top of the screen). It's useless until touch support is implemented. |
| `mod_file`            | (none)  | some filename        | Loads an override archive (MPM or RAS) from the `ux0:/data/maxpayne` folder. Existing mods will not work as is.     |

Language table. Note that you can probably skip the .msf files if you want translated text with original audio.
| Language | Number | Required files                                                                                               |
|----------|--------|--------------------------------------------------------------------------------------------------------------|
| English  | `0`    | `MaxPayneSoundsv2.msf`, `x_english.ras` (these are **required** even when playing with a different language) |
| French   | `1`    | `MaxPayneSoundsFrenchv2.msf`, `x_french.ras` |
| Spanish  | `2`    | `MaxPayneSoundsSpanishv2.msf`, `x_spanish.ras` |
| Italian  | `3`    | `MaxPayneSoundsItalianv2.msf`, `x_italian.ras` |
| Russian  | `4`    | `MaxPayneSoundsRussianv2.msf`, `x_russian.ras` |
| Japanese | `5`    | `MaxPayneSoundsJapanesev3.msf`, `x_japanese.ras` (note the **v3**; rename your existing .msf if it's v2) |
| German   | `6`    | `MaxPayneSoundsGermanv2.msf`, `x_german.ras` |
