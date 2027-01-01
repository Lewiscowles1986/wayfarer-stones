# Wayfarer Stones

A mod for [Horizon](https://github.com/horizon-rust/horizon) (Minecraft: Java Edition 26.3 in Rust). Place stones around
your world, activate them, and travel between the ones you know.

## How to play

- **Place** a stone. You own it, and it gets a name you can change. It is two blocks tall, so it needs room above it.
- **Activate** a stone by right-clicking it once. It joins your list.
- **Travel** by right-clicking a stone: pick a destination on the screen, or search for it. You land beside the stone, or
  on top if its sides are blocked. A stone with nowhere safe to land refuses the travel and charges nothing.
- **The cost** is in experience levels, and most travels are free: under 1,000 blocks costs nothing, then a level, and
  one more for each further 12,000 blocks, so only a haul of tens of thousands of blocks comes near the most a travel
  can cost, 5 (at about 50,000 blocks). Between dimensions it is 3 levels, whatever the distance.
- **Away from a stone**, a Wayfarer's Scroll opens the same screen from anywhere, and the travel uses it up.
- **Villages** generated with the mod on have a stone of their own, of the plains, desert, savanna, snowy and taiga kinds.
  Anyone may break it, and only an operator renames it.

Only a stone's owner or an operator can break it. Breaking either block removes the stone and gives one item.

The text is in English and Russian, following the game's language.

## Recipes

**Wayfarer Stone**, on a crafting table:

|   |   |   |
|---|---|---|
| Stone | Stone | Stone |
| Stone | Lodestone | Stone |
| Stone | Stone | Stone |

**Wayfarer's Scroll**, anywhere: Paper and an Ender Pearl.

## Commands

| Command | What it does |
|---|---|
| `/wayfarer` | Opens the screen |
| `/wayfarer list` | Lists the stones you know |
| `/wayfarer to <name>` | Travels to a stone |
| `/wayfarer name <name>` | Renames your stone, within 4 blocks of it |
| `/wayfarer forget <name>` | Takes a stone off your list |
| `/wayfarer global <name>` | Makes a stone known to everyone (operators) |
| `/wayfarer remove <name>` | Removes a stone from the list, leaving its blocks (operators) |

## Settings

Each world keeps its settings in `horizon-wayfarer-stones/config.json`, in the world's folder. The mod writes the
file, and is the source of truth for it: a file from an older version of the mod takes the mod's own settings the
next time its world is opened, and is written again with the version that did it (`version`). A world that has been
tuned by hand can keep its numbers for good with `follow_mod_version: false`.

| Setting | Default | What it does |
|---|---|---|
| `version` | the mod's | The mod version that last wrote these settings (set by the mod) |
| `follow_mod_version` | true | An older file takes the mod's settings on load; false keeps this world's own |
| `xp_levels_cost` | 1 | Levels a travel costs (0: free) |
| `blocks_per_level` | 12000 | One more level per this many blocks past the free ones (0: never) |
| `max_levels_cost` | 5 | The most a travel costs (0: no limit) |
| `cross_dimension_multiplier` | 3 | Multiplies the cost between dimensions |
| `free_within_blocks` | 1000 | Free within this many blocks (0: never) |
| `cooldown_seconds` | 10 | Wait between travels (0: none) |
| `warmup_seconds` | 0 | Stand still this long before travelling |
| `owner_only_break` | true | Only the owner or an operator breaks a stone |
| `wayfarers_scroll` | true | Scrolls work; without them, travel only from a stone |
| `travel_anywhere` | false | Travel from anywhere, without a stone or a scroll |
| `max_stones_per_player` | 0 | Stones one player may own (0: no limit) |
| `name_pool` | a list | Names new stones draw from |

## Good to know

- The mod is one native package, `wayfarer_stones_native`: its code, textures, text, recipes and villages are all in
  it. Install it, and the launcher builds it for your Horizon. 0.8.4 is built on Nightly 2026-12-24 (ee172b7), with
  Horizon's mod API.
- **Coming from 0.7 or older:** update `wayfarer_stones_native` (launchers from 0.2.70 no longer load the old
  `.hnmod`), and remove the separate `wayfarer_stones` (assets) if you still have it: both use the `wayfarer_stones`
  namespace, and the game keeps only one of them. Your stones stay: the blocks, `horizon-wayfarer-stones/` in each
  world and its settings are the same.
- Every player needs the mod to use the screen. A gamepad can close it but not click on it.
- It runs with your account's permissions, as every native mod does.

## Build

The package is the `wayfarer_stones/` folder: `horizon-mod.toml`, `Cargo.toml`, `src/`, `assets/` and `data/`. The
repository's tools and publishing stay outside it, since a package takes only its own files.

```sh
tools/check.sh                                  # cargo check, then the rules' tests
horizon-launcher native-build wayfarer_stones --instance NAME --trust-native-code
cd wayfarer_stones && cargo horizon-mod build   # target/horizon-mod/wayfarer_stones_native.hmod
python tools/game_test.py GAME_FOLDER CTL INSTANCE VERSION   # in the game, through the launcher's Play
```

Any `cargo horizon-mod` command fetches the pinned SDK into `wayfarer_stones/.horizon/sdk/` (never committed).
`Cargo.lock` is `horizon-launcher native-lock`'s: registry pins only, at the versions the pinned Horizon uses;
`tools/check.sh` keeps it as it is. `cargo horizon-mod` comes from
`cargo install --git https://github.com/horizon-rust/horizon --rev ee172b7b26ebc080a62d0914363e5e3c4de68c84 cargo-horizon-mod`.
`python tools/make_textures.py` and `python tools/make_structures.py` redraw the textures and the village templates.

## License

MIT
