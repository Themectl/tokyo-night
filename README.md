# Tokyo Night

A [themectl](https://github.com/Nico-Mayer/themectl) theme.

```bash
themectl install https://github.com/themectl/tokyo-night
```

## Variants

| variant | appearance |
| --- | --- |
| `tokyo-night:night` | dark |
| `tokyo-night:storm` | dark |
| `tokyo-night:day` | light |

## Integrations

| integration | source |
| --- | --- |
| ghostty, helix | theme name only |
| zed | [ssaunderss/zed-tokyo-night](https://github.com/ssaunderss/zed-tokyo-night) |
| yazi | [folke/tokyonight.nvim](https://github.com/folke/tokyonight.nvim) extras |
| windows-terminal | scheme from [iTerm2-Color-Schemes](https://github.com/mbadolato/iTerm2-Color-Schemes) |

The folke `extras/windows_terminal` files start with a `#` comment line, which
is not valid JSON, so the scheme comes from iTerm2-Color-Schemes instead.

Watch the yazi extras: they have been out of step with current yazi before. If
upstream breaks again, bundle local `yazi-flavor.toml` files here.
