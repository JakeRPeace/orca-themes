# Saltbloom

![Saltbloom palette study](images/cover.png)

Saltbloom Dark pairs a deep blue-green editor with apricot highlights. Saltbloom Light pairs cream paper with fired clay. Both use sage for strings, orchid for numbers and sea glass for functions where the language exposes those tokens.

## Install in Orca

In **Settings → Plugins**, open the add menu, choose **Git URL**, and paste the pinned release.

```text
https://github.com/JakeRPeace/saltbloom.git#v1.0.0
```

Install and enable Saltbloom, then follow steps 3 and 4 below.

### Local installation and theme selection

1. If you downloaded the ZIP, unzip it first.
2. In Settings → Plugins, open the add menu and choose Local folder. Select the saltbloom folder containing orca-plugin.json. Install and enable Saltbloom.
3. In Appearance, assign Saltbloom Light and Saltbloom Dark to their respective modes. Choose System to follow your OS.
4. In Terminal settings, select the matching Saltbloom themes for the light and dark palettes.

The plugin contains only data and requests no capabilities. The preview illustrates the palette. Syntax highlighting varies by language and terminal programs can supply their own colors.

## Contrast

| Editor | Text | Lowest custom syntax color |
| --- | ---: | ---: |
| Dark | 12.24:1 | 7.35:1 |
| Light | 11.15:1 | 5.48:1 |

Ratios use sRGB relative luminance on each editor background. The terminal preserves conventional ANSI black and white for programs that use them as backgrounds.

Built against the [Orca plugin catalog](https://github.com/stablyai/orca-plugins/tree/07590d2c7bdc8c6c9299123106b9e0525656a411).
