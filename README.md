# Blackwire

An [OpenIDEA](https://github.com/l0ng-ai/openidea) plugin with eight dark themes on pure black, with a terminal and
hacker look: the text, borders, caret and selection all take the colour of the variant. Rainbow gives each part its own
colour instead, with an RGB gradient on the window frame, the selected tab, buttons and switches.

| Theme            | Main colour | Errors | Warnings   |
| ---------------- | ----------- | ------ | ---------- |
| Blackwire Green  | `#00ff66`   | red    | amber      |
| Blackwire Cyan   | `#00e5ff`   | red    | amber      |
| Blackwire Amber  | `#ffb000`   | red    | pale yellow |
| Blackwire Violet | `#a066ff`   | red    | amber      |
| Blackwire Pink   | `#ff3ec8`   | red    | amber      |
| Blackwire Red    | `#ff2d2d`   | yellow | cyan       |
| Blackwire White  | `#ffffff`   | red    | amber      |
| Blackwire Rainbow | RGB gradient | red | amber |

The editor and tool window background is `#000000` in all eight. Blackwire Red shows errors in yellow and warnings in
cyan, because red text would hide them. Terminal ANSI colours keep their usual meaning in every variant.

## Use

Open **Settings › Plugins**, select Blackwire and press **Apply** next to a theme. **Use Default Theme** switches back.
Each theme also appears as a colour scheme in **Settings › Editor › Color Scheme**, so you can keep its syntax colours
under another UI theme.

The plugin is data only: no code, no permissions. A theme cannot animate, so the Rainbow gradient stands
still, and there is no glow or font.

## Check

```sh
openidea-plugin check   # validates the package as the IDE would install it
openidea-plugin link    # load this folder in the IDE, then Settings › Plugins
```

## Licence

MIT, see `LICENSE`. The palettes and the icon are original. No fonts or other third-party assets are included.
