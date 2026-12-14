# ECU remote: a MISS-ELS-UI theme

A remote control panel like those in Dutch emergency vehicles, as a theme for [MISS-ELS-UI](https://github.com/JustinRijsdijk/MISS-ELS-UI): a dark housing with lit keys for the signals, alley lights, takedown lights, PD lights, stop and follow matrix, amber signals and power. Plain HTML, CSS and JavaScript on the theme SDK [`@justinrijsdijk/miss-els-ui-theme-sdk`](https://www.npmjs.com/package/@justinrijsdijk/miss-els-ui-theme-sdk), without a build step.

## Installing

Download this repository and put it in your server's `resources` as `honac` (the folder name is the theme's name), then start it after MISS-ELS-UI:

```cfg
ensure MISS-ELS
ensure MISS-ELS-UI
ensure honac
```

Pick it with `Config.Theme = 'honac'` in MISS-ELS-UI's `config.lua`, per vehicle with `Config.VehicleThemes = { police3 = 'honac' }`, or in game with `/elsui theme honac` when players may pick their own.

It also works as a folder theme: copy it to `MISS-ELS-UI/themes/honac/` (it has a `theme.json`).

## The keys

Each key switches a light stage of the vehicle:

| Key                                                                                                                       | Does                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Optical and audible signals (pink)                                                                                        | Siren on with the first allowed tone (turning stage 1 on first when needed), or siren off                 |
| Optical signals (blue)                                                                                                    | Stage 1                                                                                                   |
| Alley light left / right, Takedown lights, PD lights (green), Stop matrix front / rear, Follow matrix rear, Amber signals | The stage with a matching name, e.g. "Takedown", "Alley links", "Stop voor", "Volg", "Amber" or "Warning" |
| KK                                                                                                                        | Short press: the grille flashers stage. Hold: flashing high beams                                         |
| Power                                                                                                                     | Everything off, and the remote goes to standby; press again to switch it back on                          |

Keys without a matching stage on the vehicle are dimmed. To link keys to stages yourself, edit `buttons.json`: a number is a stage number, a text is matched against the stage names (a regular expression, case-insensitive). The `label` is the text on the housing.

```json
{
  "label": "ECU REMOTE",
  "keys": { "optical": 1, "takedown": 4, "alleyLeft": "^left alley" }
}
```

Key names: `sirenSignals`, `optical`, `alleyLeft`, `takedown`, `alleyRight`, `command`, `grille`, `stopFront`, `stopRear`, `follow`, `amber`, `power`.

## Textures

The look is drawn in CSS and SVG. To use textures instead, set the `--texture-housing`, `--texture-plate` and `--texture-key` variables at the top of `style.css` to images in this folder, and add the images to `files` in `fxmanifest.lua`.

## Development

With [Node.js](https://nodejs.org):

```bash
npm install      # also updates sdk/ to the latest 1.x theme SDK
npm run dev      # http://localhost:5173, with a demo vehicle
```

After `npm install`, editors like VS Code know the SDK's types (`jsconfig.json`) and check the JavaScript.

## License

MIT
