# brendwlb

bren's build of [dwlb](https://github.com/kolunmi/dwlb) by kolunmi, the bar
for [dwl](https://codeberg.org/dwl/dwl), based on upstream commit `c1640a9`
(2025-05-03). It shows the tags, the focused
window's title and a status text with clickable regions.

## What it changes

- Vacant tags are hidden, and the bar sits at the bottom.
- Stock dwl colors (`#222222`, `#005577`, `#eeeeee`, `#bbbbbb`) and
  `monospace:size=14`.
- Ten tags; the tenth is named with a private-use glyph from a font in
  [dotfiles](https://github.com/Magneedo/dotfiles).
- Fixes: each output owns its layout text, status text arriving in pieces or
  empty is handled, the scale option is validated, and commands reach exactly
  the socket they name.
- The Wayland protocol sources are generated at build time instead of being
  kept in the repo.

## Build and install

You need wayland, wayland-protocols, pixman and fcft. The Makefile builds with
`-march=native` and the hardening flags Arch's packages get (fortified libc
calls, stack clash and control-flow protection, full RELRO).

```sh
make
doas make install
```

`config.h` holds bren's settings. For your own, delete it, run `make` and edit
the copy made from `config.def.h`.

## Use

Pipe dwl's status into it from the script dwl starts with `-s`:

```sh
dwl -s 'dwlb'
```

Set the status text from anywhere; `^lm(command)` … `^lm()` makes a region
that runs a command on a left click, and `^fg(color)` and `^bg(color)` set
colors:

```sh
dwlb -status all 'text ^lm(foot)click me^lm() text'
```

`dwlb -h` lists every option and command.

## Related

- [brendwl](https://github.com/Magneedo/brendwl): the compositor.
- [dotfiles](https://github.com/Magneedo/dotfiles): the status script
  (`statusd`) and the session scripts.
- [brenOS](https://github.com/Magneedo/brenOS): installs all of it on a fresh
  Artix system.

## License

GPL-3.0, like dwlb: see [LICENSE](LICENSE), which also carries the notices of
dtao, dzen, wlroots, sway and the Wayland book's examples.
