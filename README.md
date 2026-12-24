# Example: Arena

Two teams against each other. Each appears at its own end of the map, the fallen come back after five
seconds, the first team to bring down enough players wins. No director and no boss; the score to win is picked in
the lobby, the score stands in the HUD.

One of the example mods of the game Direction Down: play it, take it apart, start your own from it.

## Play it

In the game's client (**Mods**, **My mods**) or in the game's mods menu, install `vblacksquare/direction-down-example-arena`.

## Find it

Tags: `mode`, `teams`.

The list of mods finds it by its name, its author and these words. The repository has the tags as GitHub topics too,
beside `direction-down-mod`, which is what puts a mod on the list.

## Change it

The installed game runs the mod straight from this folder (on macOS the program is inside the `.app`):

```bash
<game> -- --mod-dev="$PWD"
```

`reload` in the console takes a change in. `--check-mod="$PWD"` says what is wrong with the mod, `--pack-mod="$PWD"` makes
`build/example_arena.pck`. The mod API is described in `docs/modding.md` and `docs/modding-tutorial.md`, which come with the game.
For a mod of your own change `id`, `name`, `author` and `repo` in `mod.json`, and the folder's texts in `lang/`.

`tools/release.sh` releases the next version: it writes `version` into `mod.json`, commits, tags `v<version>` and says
what to push. On the tag the workflow packs the mod and attaches the pack. What changed is in `CHANGELOG.md`.

## Where it comes from

The original is part of the game's sources, whose tests run it. This repository is a copy that follows it.
