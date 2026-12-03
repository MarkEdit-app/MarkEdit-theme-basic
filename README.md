# MarkEdit-theme-basic

[Basic](https://cm6-themes.netlify.app/) Light and Dark for [MarkEdit](https://github.com/MarkEdit-app/MarkEdit).

- [CSS theme](dist/markedit-theme-basic.css) for **MarkEdit v1.38.0+**, following the editor window's appearance and preserving font family, size, and spacing settings.
- [Legacy JavaScript theme](dist/markedit-theme-basic.js), retained for compatibility with older builds and using [MarkEdit-theming](https://github.com/MarkEdit-app/MarkEdit-theming).

<img width="344" title="Basic Light" src="https://github.com/user-attachments/assets/f23bc7bf-49df-42fa-92c2-7452e8d0dec0" /> <img width="344" title="Basic Dark" src="https://github.com/user-attachments/assets/45dc0def-1476-4a2b-9650-63eac51f2d8e" />

For CSS customization, see MarkEdit's [Theming guide](https://github.com/MarkEdit-app/MarkEdit/wiki/Theming). Keep personal overrides in `editor.css` instead of modifying the installed theme.

## Installation

Install from the [MarkEdit Extension Registry](https://markedit-app.github.io/extensions/#markedit-theme-basic).

Fresh CSS installations select Basic for both appearances without restarting. When updating an enabled JavaScript installation to CSS, relaunch once to select its replacement automatically. Legacy theme-specific customizations are not transferred.

## Settings

The CSS theme works like a built-in theme: choose its light and dark palettes in **Settings**. Switching CSS themes does not require restarting.

The following configuration applies **only to the legacy JavaScript build**. In [settings.json](https://github.com/MarkEdit-app/MarkEdit/wiki/Customization#advanced-settings), its defaults are:

```json
{
  "extension.markeditThemeBasic": {
    "enabledMode": "both"
  }
}
```

- `enabledMode`: Enabled color scheme (`both`, `light`, `dark`, or `none` to disable).

For legacy color overrides, see the [MarkEdit-theming customization guide](https://github.com/MarkEdit-app/MarkEdit-theming/wiki#customization).

## Development

The [CSS stylesheet](dist/markedit-theme-basic.css) is authored directly and needs no build step.

`yarn install && yarn build` rebuilds the **legacy JavaScript** locally in `dist`, preserving the CSS file. It does not install or copy either build into MarkEdit.

## Credits

The palettes and syntax colors are adapted from [cm6-themes](https://github.com/craftzdog/cm6-themes), using `cm6-theme-basic-light` and `cm6-theme-basic-dark` v0.2.0. Editor controls use the palettes adapted to MarkEdit. Attribution and the MIT license are included in the stylesheet.
