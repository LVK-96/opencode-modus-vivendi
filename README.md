# Modus Vivendi Theme for OpenCode

A dark theme for [OpenCode](https://opencode.ai) based on the [Modus Vivendi](https://protesilaos.com/emacs/modus-themes) color scheme by Protesilaos Stavrou.

![Screenshot](screenshot.png)

## Installation

1. Clone this repository into your OpenCode themes directory:

```bash
git clone https://github.com/LVK-96/opencode-modus-vivendi.git ~/.config/opencode/themes/modus-vivendi
```

2. Set the theme in your OpenCode configuration:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "theme": "modus-vivendi"
}
```

## Color Palette

| Color           | Hex       | Usage                    |
|-----------------|-----------|--------------------------|
| Background      | `#000000` | Main background          |
| Foreground      | `#ffffff` | Primary text             |
| Cyan            | `#00d3d0` | Primary accent           |
| Blue Warmer     | `#79a8ff` | Secondary accent         |
| Magenta Cooler  | `#b6a0ff` | Keywords, accents        |
| Green           | `#44bc44` | Success, additions       |
| Red             | `#ff5f59` | Errors, deletions        |
| Yellow Warmer   | `#fec43f` | Warnings                 |

## License

This theme is licensed under the [GPL-3.0](LICENSE), the same license as the original [Modus themes](https://github.com/protesilaos/modus-themes) by Protesilaos Stavrou.
