# Sauna Cedar — a Thunderbird theme

A warm, light theme for Thunderbird in cedar and pale wood tones, with dark ink text and a single ember accent on the active tab and focused fields. It is built to be easy on the eyes for a full day of mail.

![Color preview (illustration of the palette, not a screenshot)](screenshots/preview-1280x800.png)

## Install

- From Thunderbird Add-ons: search for "Sauna Cedar" in Add-ons and Themes.
- From source: download `sauna-cedar-1.0.0.xpi` from Releases (or zip the files listed below), then in Thunderbird open Add-ons and Themes, click the gear icon, choose "Install Add-on From File" and pick the file.

Works with Thunderbird 128 and newer.

## Palette

| Role | Color | Text on it | Contrast |
| --- | --- | --- | --- |
| Tab strip (frame) | `#e6cfae` cedar | `#2b1d12` ink | 10.8 : 1 |
| Toolbar and active tab | `#f6ead8` pale wood | `#2b1d12` ink | 13.7 : 1 |
| Folder pane | `#fbf4e9` | `#2b1d12` ink | 14.9 : 1 |
| Search field, menus | `#fffaf2` | `#2b1d12` ink | 15.7 : 1 |
| Selected row | `#f9d3b4` ember tint | `#2b1d12` ink | 11.7 : 1 |
| Accent (tab line, focus ring) | `#f0762e` ember | — | — |

Every text pair passes WCAG AA (4.5 : 1) with a wide margin. The theme sets `color_scheme` to `light`, so message content stays in light mode too.

## Files

- `manifest.json` — the whole theme (colors only, no scripts, no permissions)
- `icons/` — add-on icon in 32, 64 and 128 px
- `LICENSE` — MIT

Build the package:

```sh
zip -r -X sauna-cedar-1.0.0.xpi manifest.json icons LICENSE
```

## Privacy

A static theme has no code. It cannot read your mail, it makes no network requests and it collects nothing.

## License

MIT © 2026 DIVELUX Inc.

Made by DIVELUX, a small family brand in Irvine, California that makes handmade wool sauna hats. More free sauna tools: https://diveluxsaunahat.com/pages/sauna-tools
