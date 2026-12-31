# kaiki-theme-base

The base themes of [KaikiDE](https://github.com/LapisuZXC/KaikiDE) besides Kage,
which is built in. KaikiDE's installer imports this repository; by hand:

```sh
kaiki theme import https://github.com/LapisuZXC/kaiki-theme-base
```

| Theme | What it looks like |
|---|---|
| `shiro` | Sumi-e: warm washi paper, slate charcoal and cinnabar (light) |
| `yomi` | Twilight violet dusk, pale lavender and rose |

An import can be repeated: a theme you have not changed gets the files it is
missing and keeps your settings. For a theme you have changed, add
`--keep`: it adds only the wallpapers and leaves your version alone.

## Dependencies

- **KaikiDE 0.6.0 or newer.** Yomi uses the window animation `gaze`, which 0.5.0 does not
  know and refuses. In 0.4.0 both themes are built in.
- **From KaikiDE's base packages:** `ttf-jetbrains-mono-nerd`, `noto-fonts-cjk` and the
  cursors of `bibata-cursor-theme`.
- KaikiDE keeps a copy of each `theme.json` in `configs/moved/themes/`, for machines that
  used the theme when it was built in. A change here goes there too.

## Layout

Each top-level directory is one bundle:

- a **theme**: `theme.json` plus optional `wallpapers/`, `logos/`, `emblems/`, `fonts/`, `cursors/`;
- a **wallpaper pack**: `pack.json` (`{"theme": "<id>", "default": "<file>"}`) plus `wallpapers/`.
  It adds wallpapers to an existing theme instead of replacing it.

## Art

| File | Author and source | License |
|---|---|---|
| `shiro/wallpapers/01-tohaku-pine-trees.jpg` | Hasegawa Tohaku, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Hasegawa_Touhaku_-_Pine_Trees_-_Google_Art_Project.jpg) | public domain (PD-Old-Art) |
| `shiro/logos/shiro.png` | David Revoy, [Shichimi quick sketch](https://www.peppercarrot.com/0_sources/0ther/sketchbook/hi-res/2017-01-14_shichimi-quick-sketch_by-David-Revoy.jpg); cropped, the pencil lines made into an alpha mask, scaled to 512×512 | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) |
| `yomi/wallpapers/01-system-dark-david-revoy.jpg` | David Revoy, [System dark](https://www.peppercarrot.com/0_sources/0ther/wallpapers/hi-res/2016-12-04_System-dark_by-David-Revoy.jpg); unmodified | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) |
| `yomi/logos/yomi.png` | lapisu, drawn for KaikiDE | [MIT](https://github.com/LapisuZXC/KaikiDE/blob/main/LICENSE) |
| `yomi/wallpapers/katana.png` | from an aggregator site; original artist unknown | none known |

The last one is not offered under a license by this repository. If you own it and
want it removed, open an issue and it will be. The `theme.json` files are MIT, as
KaikiDE is.
