# kaiki-theme-base

Extra themes and wallpaper packs for [KaikiDE](https://github.com/LapisuZXC/KaikiDE).
They live here, apart from KaikiDE itself, because some of the art comes from
third parties and is not covered by KaikiDE's licenses.

```sh
kaiki theme import https://github.com/LapisuZXC/kaiki-theme-base
```

| Bundle | What it adds |
|---|---|
| `yomi/` | a wallpaper for the built-in Yomi theme, selected as its default |

## Layout

Each top-level directory is one bundle:

- a **theme**: `theme.json` plus optional `wallpapers/`, `logos/`, `emblems/`, `fonts/`, `cursors/`;
- a **wallpaper pack**: `pack.json` (`{"theme": "<id>", "default": "<file>"}`) plus `wallpapers/`.
  It adds wallpapers to an existing theme instead of replacing it.

## Art

All art belongs to its authors. Nothing here is offered under a license by this
repository. If you own a piece and want it removed, open an issue and it will be.

| File | Source |
|---|---|
| `yomi/wallpapers/katana.png` | wallpaper from an aggregator site; original artist unknown |
