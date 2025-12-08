# Supabase Theme for Visual Studio Code

<div align="center">
<img src="./images/icon.png" alt="Supabase Theme for Visual Studio Code" width="200">

[![Version](https://vsmarketplacebadge.com/version-short/enbonnet.supabase-theme.svg?color=3ECF8E&style=for-the-badge&label=VS%20Code%20Marketplace)](https://marketplace.visualstudio.com/items?itemName=enbonnet.supabase-theme)
[![Installs](https://vsmarketplacebadge.com/installs/enbonnet.supabase-theme.svg?color=33B074&style=for-the-badge)](https://marketplace.visualstudio.com/items?itemName=enbonnet.supabase-theme)
[![Open VSX Version](https://img.shields.io/open-vsx/v/enBonnet/supabase-theme?color=9B8AE0&label=Open%20VSX&style=for-the-badge)](https://open-vsx.org/extension/enBonnet/supabase-theme)
</div>

## Description

This is the non-official Supabase Theme for Visual Studio Code, inspired by the [Supabase](https://supabase.com/) brand colors.

## Preview

### Base
<div align="center">
<img src="./images/screenshots/base.png" alt="Supabase Theme for Visual Studio Code" width="600">
</div>

### Soft
<div align="center">
<img src="./images/screenshots/soft.png" alt="Supabase Theme for Visual Studio Code" width="600">
</div>

## Color Palette

This theme uses a tropical-inspired color palette derived from the Supabase brand with deep forest/emerald aesthetics:

| Role | Color | Hex | Preview |
|------|-------|-----|---------|
| Background | Deep Forest | `#0D1F17` | ![#0D1F17](https://via.placeholder.com/20/0D1F17/0D1F17) |
| Foreground | Soft Greenish-White | `#F0F5F1` | ![#F0F5F1](https://via.placeholder.com/20/F0F5F1/F0F5F1) |
| Selection | Forest Highlight | `#1C3A2D` | ![#1C3A2D](https://via.placeholder.com/20/1C3A2D/1C3A2D) |
| Comments | Muted Sage | `#5A8F70` | ![#5A8F70](https://via.placeholder.com/20/5A8F70/5A8F70) |
| Cyan | Primary Brand Mint | `#3ECF8E` | ![#3ECF8E](https://via.placeholder.com/20/3ECF8E/3ECF8E) |
| Green | Mid-tone Green | `#33B074` | ![#33B074](https://via.placeholder.com/20/33B074/33B074) |
| Orange | Warm Gold | `#E8A84C` | ![#E8A84C](https://via.placeholder.com/20/E8A84C/E8A84C) |
| Pink | Soft Rose | `#CF6B8E` | ![#CF6B8E](https://via.placeholder.com/20/CF6B8E/CF6B8E) |
| Purple | Soft Lavender | `#9B8AE0` | ![#9B8AE0](https://via.placeholder.com/20/9B8AE0/9B8AE0) |
| Red | Coral Red | `#E05D57` | ![#E05D57](https://via.placeholder.com/20/E05D57/E05D57) |
| Yellow | Bright Lime-Yellow | `#E0D94C` | ![#E0D94C](https://via.placeholder.com/20/E0D94C/E0D94C) |

### UI Variants

| Variable | Hex | Purpose |
|----------|-----|---------|
| BGDarker | `#06110C` | Darkest forest |
| BGDark | `#0A1812` | Dark panels/sidebars |
| BG | `#0D1F17` | Main editor background |
| BGLight | `#142C22` | Mid-tone forest |
| BGLighter | `#1C3A2D` | Hover states/highlights |

### ANSI Terminal Colors

| ANSI | Name | Hex | Bright Hex |
|------|------|-----|------------|
| 0/8 | Black | `#0A1812` | `#5A8F70` |
| 1/9 | Red | `#E05D57` | `#E87872` |
| 2/10 | Green | `#33B074` | `#3ECF8E` |
| 3/11 | Yellow | `#E0D94C` | `#E8E066` |
| 4/12 | Blue | `#9B8AE0` | `#B0A0F0` |
| 5/13 | Magenta | `#CF6B8E` | `#D880A0` |
| 6/14 | Cyan | `#3ECF8E` | `#5EDAD0` |
| 7/15 | White | `#F0F5F1` | `#FFFFFF` |

## 🌟 Get it now

- **[Visual Studio Code Marketplace](https://marketplace.visualstudio.com/items?itemName=enbonnet.supabase-theme)**
- **[Open VSX Registry](https://open-vsx.org/extension/enBonnet/supabase-theme)**

## 🚀 Installation

### VS Code Marketplace

1. Open **Extensions** in VS Code (`Ctrl+Shift+X` / `Cmd+Shift+X`)
2. Search for `Supabase Theme`
3. Click **Install**
4. Open command palette (`Ctrl+Shift+P` / `Cmd+Shift+P`)
5. Search for `Color Theme` and select **Supabase Theme** or **Supabase Theme Soft**

### Alternative Installation Methods

#### Quick Install (VSIX)
1. Download the latest `.vsix` from [Releases](https://github.com/enBonnet/supabase-theme-vscode/releases)
2. Run: `code --install-extension supabase-theme-x.x.x.vsix`

#### Open VSX (VSCodium/OpenVSCode)
1. Open Extensions view
2. Search for `Supabase Theme`
3. Click **Install**

## 🎨 Theme Variants

- **Supabase Theme** - Vibrant, high-contrast version with the full Supabase color experience
- **Supabase Theme Soft** - Muted, desaturated version for reduced eye strain during long coding sessions

## 🛠 Development

### Prerequisites

- [Node.js](https://nodejs.org/) (v18+)
- [pnpm](https://pnpm.io/) or npm

### Setup

```bash
# Install dependencies
pnpm install

# Build the theme
pnpm run build

# Package the extension
pnpm run package
```

### Project Structure

```
├── src/
│   └── supabase.yml      # Theme source file (YAML)
├── theme/
│   ├── supabase.json     # Generated theme
│   └── supabase-soft.json
├── scripts/
│   ├── build.js          # Build script
│   └── generate.js       # Theme generator
└── images/
    └── icon.png          # Extension icon
```

## 💡 Inspiration

This theme is based on the [Dracula Theme](https://draculatheme.com/) schema, with colors adapted from the Supabase brand palette featuring a green and black color palette.

## 📄 License

[MIT License](LICENSE)

---

<div align="center">
Made with 💚 by <a href="https://github.com/enBonnet">Ender Bonnet</a>

[![GitHub Stars](https://img.shields.io/github/stars/enBonnet/supabase-theme-vscode?style=social)](https://github.com/enBonnet/supabase-theme-vscode/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/enBonnet/supabase-theme-vscode?style=social)](https://github.com/enBonnet/supabase-theme-vscode/network/members)
</div>
