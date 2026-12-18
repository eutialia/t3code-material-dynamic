# Material Dynamic for [T3 Code](https://github.com/pingdotgg/t3code)

A Material-palette theme for T3 Code that moves while the agent works.

The conversation sits on a faint dotted grid. While an agent is thinking, working, or streaming a reply, a glowing band sweeps across the grid and diffuses softly behind the frosted reading column; it fades out when the agent goes idle. Light and dark palettes are included and follow your system appearance.

| Dark | Light |
|---|---|
| ![Material Dynamic, dark](screenshots/dark.png) | ![Material Dynamic, light](screenshots/light.png) |

![The working animation](screenshots/working.gif)

## Install

### From the app

1. Download [`material-dynamic.json`](material-dynamic.json).
2. In T3 Code, open **Settings → Appearance → Create theme → Import theme**.
3. Drop the file in, or paste its contents.

### From the terminal

On the machine that runs T3 Code:

```bash
curl -LO https://raw.githubusercontent.com/eutialia/t3code-material-dynamic/main/material-dynamic.json
~/.t3/bin/t3 theme set material-dynamic.json
```

This publishes the theme on that machine and switches its web and desktop clients to it.

### Switching back

Run `~/.t3/bin/t3 theme set t3-chat`, or press `Cmd+Option+A` (`Ctrl+Alt+A` on Windows and Linux) and pick another theme.

## Notes

- The animation stops when your OS has **Reduce motion** turned on.
- The extra styling is custom CSS stored inside the theme file. It loads nothing from the network. A T3 Code build without theme CSS support still applies the colors and ignores the CSS.
- The theme restyles chat markdown (tables, inline code, links, quotes) and the sidebar's thread rows to match the palette.

## License

[MIT](LICENSE)
