# PeerTube Theme: Dracula

A dark theme for [PeerTube](https://joinpeertube.org) based on the [Dracula](https://draculatheme.com) color palette.

## Dracula Color Palette

The [Dracula specification](https://spec.draculatheme.com) defines a consistent set of colors used across 300+ apps and tools. This theme maps those colors to PeerTube's CSS variable system.

### Base Colors

| Dracula Name | Hex       | PeerTube Variable    | Usage                                     |
|--------------|-----------|----------------------|-------------------------------------------|
| Background   | `#282A36` | `--bg`               | Main page background                      |
| Current Line | `#44475A` | `--input-bg-in-secondary`, `--active-icon-bg`, `--border-color` | Input fields, active states, borders |
| Foreground   | `#F8F8F2` | `--fg`               | Body text, active icons                   |
| Comment      | `#6272A4` | _(scrollbar hover)_  | Subtle interactive elements               |

### Accent Colors

| Dracula Name | Hex       | PeerTube Variable    | Usage                                     |
|--------------|-----------|----------------------|-------------------------------------------|
| Purple       | `#BD93F9` | `--primary`          | Primary actions, buttons, active elements |
| Cyan         | `#8BE9FD` | `--secondary`, `--link-color`, `--yellow` | Links, nav/tab accents, secondary highlights |
| Green        | `#50FA7B` | `--green`, `--color-success` | Success states, confirmations       |
| Orange       | `#FFB86C` | `--orange`, `--color-warning` | Warning states, caution indicators |
| Red          | `#FF5555` | `--red`, `--color-danger` | Error states, destructive actions      |
| Pink         | `#FF79C6` | `--pink`             | Available for plugin/component use        |

### Derived Colors

Some PeerTube variables don't map directly to a Dracula palette color but are derived from them to maintain visual consistency:

| Hex       | Derived From       | PeerTube Variable           | Usage                          |
|-----------|--------------------|-----------------------------|--------------------------------|
| `#21222C` | Background, darker | `--bg-secondary`            | Secondary backgrounds, sidebar |
| `#343746` | Background, lighter| `--input-bg`                | Input field backgrounds        |
| `#a07de0` | Purple, muted      | `--border-primary`, `--alert-primary-bg` | Primary borders, alert backgrounds |

### Design Decisions

- **Purple as primary**: Dracula's purple is the most recognizable color in the palette and serves as the main interactive color for buttons, links, and focus states.
- **Cyan replaces yellow**: PeerTube uses `--yellow` for nav/tab accents. The original Dracula yellow (`#F1FA8C`) is too bright against dark backgrounds, so cyan (`#8BE9FD`) is used instead for better readability and contrast.
- **Cyan as secondary accent**: The `--secondary` variable uses cyan to complement purple in navigation and tab elements.
- **Link hover uses purple**: Links start cyan and transition to purple on hover, creating a cohesive feel between interactive and navigational elements.
- **Comment gray for subtle UI**: Dracula's Comment color (`#6272A4`) is reserved for low-priority elements like scrollbar hover states, keeping it out of the main interface.

## Installation

### From the PeerTube admin UI

Navigate to **Administration > Plugins/Themes > Search** and search for `peertube-theme-dracula`.

### From the CLI

```bash
peertube-cli plugins install --npm-name peertube-theme-dracula
```

### From a local path

```bash
peertube-cli plugins install --path /path/to/peertube-dracula-theme
```

## Compatibility

- PeerTube >= 6.0.0

## License

[MIT](LICENSE)
