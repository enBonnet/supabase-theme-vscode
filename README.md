<div align="center">
<h1>Supabase Theme for Visual Studio Code</h1>

[![Version](https://img.shields.io/github/package-json/v/enBonnet/supabase-theme-vscode?color=3ECF8E&style=for-the-badge&label=VS%20Marketplace)](https://marketplace.visualstudio.com/items?itemName=enbonnet.supabase-theme)
[![Open VSX Version](https://img.shields.io/static/v1?label=Open%20VSX&message=Download&color=9B8AE0&style=for-the-badge&logo=open-vsx)](https://open-vsx.org/extension/enBonnet/supabase-theme)
[![Downloads](https://img.shields.io/visual-studio-marketplace/d/enbonnet.supabase-theme?color=33B074&style=for-the-badge&label=Downloads)](https://marketplace.visualstudio.com/items?itemName=enbonnet.supabase-theme)

<img src="./images/icon.png" alt="Supabase Theme for Visual Studio Code" width="200">
</div>

## Table of Contents

- [Features](#-features)
- [Preview](#-preview)
- [Color Palette](#-color-palette)
- [UI Variants](#-ui-variants)
- [ANSI Terminal Colors](#-ansi-terminal-colors)
- [Supported Languages](#-supported-languages)
- [Installation](#-installation)
- [Using the Theme](#-using-the-theme)
- [Recommended Settings](#-recommended-settings)
- [Theme Variants](#-theme-variants)
- [Development](#-development)
- [Contributing](#-contributing)
- [Credits](#-credits)
- [License](#-license)

## Features

- Two hand-crafted dark variants: Standard and Soft, each with a distinct forest-ember personality
- Semantic highlighting with finely-tuned TextMate scopes across 30+ languages
- Designed for long coding sessions with a balanced contrast ratio and nature-inspired hues
- Rich tropical palette derived from the Supabase brand — deep emerald backgrounds with warm gold, soft lavender, and mint accents
- Full ANSI terminal color support for an integrated, immersive experience

## Preview

### Supabase Theme
<div align="center">
<img src="./images/screenshots/base.png" alt="Supabase Theme" width="600">
</div>

### Supabase Theme Soft
<div align="center">
<img src="./images/screenshots/soft.png" alt="Supabase Theme Soft" width="600">
</div>

## Color Palette

This theme uses a tropical-inspired color palette derived from the Supabase brand with deep forest/emerald aesthetics:

| Role | Color | Hex | Preview |
|------|-------|-----|---------|
| Background | Deep Forest | `#0D1F17` | ![#0D1F17](https://placehold.co/20x20/0D1F17/0D1F17) |
| Foreground | Soft Greenish-White | `#F0F5F1` | ![#F0F5F1](https://placehold.co/20x20/F0F5F1/F0F5F1) |
| Selection | Forest Highlight | `#1C3A2D` | ![#1C3A2D](https://placehold.co/20x20/1C3A2D/1C3A2D) |
| Comments | Muted Sage | `#5A8F70` | ![#5A8F70](https://placehold.co/20x20/5A8F70/5A8F70) |
| Cyan | Primary Brand Mint | `#3ECF8E` | ![#3ECF8E](https://placehold.co/20x20/3ECF8E/3ECF8E) |
| Green | Mid-tone Green | `#33B074` | ![#33B074](https://placehold.co/20x20/33B074/33B074) |
| Orange | Warm Gold | `#E8A84C` | ![#E8A84C](https://placehold.co/20x20/E8A84C/E8A84C) |
| Pink | Soft Rose | `#CF6B8E` | ![#CF6B8E](https://placehold.co/20x20/CF6B8E/CF6B8E) |
| Purple | Soft Lavender | `#9B8AE0` | ![#9B8AE0](https://placehold.co/20x20/9B8AE0/9B8AE0) |
| Red | Coral Red | `#E05D57` | ![#E05D57](https://placehold.co/20x20/E05D57/E05D57) |
| Yellow | Bright Lime-Yellow | `#E0D94C` | ![#E0D94C](https://placehold.co/20x20/E0D94C/E0D94C) |

## UI Variants

| Variable | Hex | Purpose |
|----------|-----|---------|
| BGDarker | `#06110C` | Darkest forest |
| BGDark | `#0A1812` | Dark panels/sidebars |
| BG | `#0D1F17` | Main editor background |
| BGLight | `#142C22` | Mid-tone forest |
| BGLighter | `#1C3A2D` | Hover states/highlights |

## ANSI Terminal Colors

| ANSI | Name | Normal | Bright |
|------|------|--------|--------|
| 0 / 8 | Black | `#0A1812` | `#5A8F70` |
| 1 / 9 | Red | `#E05D57` | `#E87872` |
| 2 / 10 | Green | `#33B074` | `#3ECF8E` |
| 3 / 11 | Yellow | `#E0D94C` | `#E8E066` |
| 4 / 12 | Blue | `#9B8AE0` | `#B0A0F0` |
| 5 / 13 | Magenta | `#CF6B8E` | `#D880A0` |
| 6 / 14 | Cyan | `#3ECF8E` | `#5EDAD0` |
| 7 / 15 | White | `#F0F5F1` | `#FFFFFF` |

## Supported Languages

This theme provides explicit TextMate scoping rules for the following languages. Additional languages are covered by general-purpose scoping.

| Language | Explicit Scopes |
|----------|----------------|
| C | `storage.type.c` |
| C# | `keyword.type.cs`, `storage.type.cs`, `punctuation.definition.tag.cs` |
| CoffeeScript | `meta.variable.assignment.destructured.object.coffee` |
| CSS / SCSS | `meta.attribute-selector.scss`, `meta.selector`, `entity.other.attribute-name.parent-selector`, `keyword.operator.other.powershell` |
| Go | `source.go storage.type` |
| GraphQL | `meta.selectionset.graphql`, `entity.name.fragment.graphql`, `variable.fragment.graphql`, `punctuation.colon.graphql` |
| Groovy | `source.groovy storage.type`, `storage.type.groovy`, `keyword.operator.navigation.groovy` |
| Haskell | `storage.type.haskell`, `constant.language.empty-list.haskell`, `meta.preprocessor.haskell` |
| Java | `meta.method-call.java`, `storage.type.java`, `storage.type.generic.java`, `keyword.operator.dereference.java` |
| JavaScript | `variable.other.constant.js`, `punctuation.section.embedded.begin.jsx`, `punctuation.section.embedded.end.jsx` |
| Lua | `support.function.any-method.lua` |
| Makefile | `entity.name.function.target.makefile`, `meta.scope.prerequisites.makefile`, `punctuation.definition.variable.makefile` |
| Markdown | `markup.heading.markdown`, `markup.quote.markdown`, `meta.paragraph.markdown`, `beginning.punctuation.definition.list.markdown`, `fenced_code.block.language`, `meta.separator.markdown` |
| Objective-C | `meta.implementation storage.type.objc`, `meta.interface-or-protocol storage.type.objc`, `storage.type.objc`, `meta.protocol-list.objc`, `meta.return-type.objc` |
| OCaml | `storage.type.ocaml` |
| Perl | `constant.other.key.perl` |
| PHP | `meta.function-call.php`, `punctuation.terminator.expression.php`, `meta.function.arguments variable.other.php`, `storage.type.php` |
| PowerShell | `keyword.operator.other.powershell`, `keyword.other.statement-separator.powershell`, `source.powershell entity.other.attribute-name` |
| Python | `string.quoted.docstring.multi.python` |
| reStructuredText | `punctuation.definition.link.restructuredtext`, `markup.raw.restructuredtext`, `meta.link.reference.def.restructuredtext`, `punctuation.definition.directive.restructuredtext`, `entity.name.directive.restructuredtext` |
| Ruby | `constant.other.symbol.hashkey.ruby`, `variable.other.readwrite.instance.ruby`, `punctuation.definition.constant.ruby` |
| Rust | `storage.class.std.rust`, `storage.type.core.rust` |
| Shell | `meta.scope.for-loop.shell`, `source.shell variable.other` |
| Swift | `keyword.expressions-and-types.swift`, `keyword.primitive-datatypes.swift`, `storage.type.attribute.swift`, `punctuation.function.swift` |
| TOML | `meta.group.toml`, `meta.group.double.toml`, `entity.name.section.toml`, `variable.other.key.toml` |
| TypeScript / TSX | `variable.other.constant.ts`, `variable.other.constant.tsx`, `punctuation.section.embedded.begin.tsx`, `punctuation.section.embedded.end.tsx` |
| YAML | `entity.name.tag.yaml`, `punctuation.definition.block.scalar.folded.yaml`, `punctuation.definition.block.scalar.literal.yaml`, `punctuation.definition.block.sequence.item.yaml`, `punctuation.separator.key-value.mapping.yaml`, `variable.other.alias.yaml` |

*All other languages benefit from comprehensive general-purpose scoping for keywords, strings, constants, variables, functions, types, punctuation, regex, and more.*

## Installation

### VS Code Marketplace
[![VS Code Marketplace](https://img.shields.io/visual-studio-marketplace/v/enbonnet.supabase-theme?style=for-the-badge&label=VS%20Code%20Marketplace&color=3ECF8E)](https://marketplace.visualstudio.com/items?itemName=enbonnet.supabase-theme)

### Open VSX Registry
[![Open VSX Registry](https://img.shields.io/open-vsx/v/enBonnet/supabase-theme?style=for-the-badge&label=Open%20VSX%20Registry&color=9B8AE0)](https://open-vsx.org/extension/enBonnet/supabase-theme)

## Using the Theme

1. Open the Command Palette (`Ctrl+Shift+P` or `Cmd+Shift+P`)
2. Type "Preferences: Color Theme" and press Enter
3. Search for "Supabase Theme"
4. Select either "Supabase Theme" or "Supabase Theme Soft" from the list

## Recommended Settings

For the best experience, add these to your `settings.json`:

```json
{
  "workbench.colorTheme": "Supabase Theme",
  "editor.fontFamily": "'Victor Mono', Monaco, Menlo, 'Courier New', monospace",
  "editor.fontSize": 16,
  "editor.lineHeight": 1.5,
  "editor.fontWeight": "600",
  "editor.wordWrap": "on"
}
```

- [Victor Mono](https://rubjo.github.io/victor-mono/)

## Theme Variants

- **Supabase Theme** — Vibrant, high-contrast version with the full Supabase color experience
- **Supabase Theme Soft** — Muted, desaturated version for reduced eye strain during long coding sessions

## Development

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
├── docs/
│   ├── index.html        # Static landing page
│   └── languages.html    # Language support page
└── images/
    ├── icon.png          # Extension icon
    └── screenshots/
        ├── base.png
        └── soft.png
```

## Contributing

Contributions are welcome! If you find any issues or have suggestions for improvements, please feel free to:

1. Open an [issue](https://github.com/enbonnet/supabase-theme-vscode/issues)
2. Submit a pull request
3. Share your feedback

## Credits

- Inspired by the beautiful [Supabase](https://supabase.com/) brand colors and design
- This theme is based on the [Dracula Theme](https://draculatheme.com/) schema, with colors adapted from the Supabase brand palette featuring tropical/beach aesthetics
- Thanks to all contributors who help improve this theme

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<div align="center">
Made with 💚 by <a href="https://enbonnet.com">Ender Bonnet</a>
</div>
