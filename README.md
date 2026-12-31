# Worlds

An AR game for fpvOS goggles, made with [fpvOS ModKit](https://github.com/gehee/fpvOS_modkit) 2.

![Worlds](cover.jpg)

**How it is played:** A world in the air to fly in: an island with tunnels, or a canyon with a river. Its option World says which. They cannot see trees, wires or people.

**Options:**

| | |
|---|---|
| World | ISLAND: tunnels, for points. CANYON: a river, on the clock. SURPRISE ME: one of the two, each flight. |
| Canyon | Each canyon has a number. Keep one to fly it again for a better time in it; with none kept, each flight has a new one. |
| Art style | NEON: lines of light on dark walls. LOW POLY: solid shapes lit by a sun. What counts is the same in both. |

**Runs on:** Caddx Ascent VRX Pro (fpvOS with ModKit 2).

**It comes with fpvOS:** there is nothing to put on. A newer version is released here, and the fpvOS Companion offers it
as an update.

**Make your own from it:** give it another `id` and `name` in `mod.json` first. `main.luau` starts the game, the other `.luau` files are its parts; `mod.json` says what it is and its options; `sounds.json` its sounds; `assets/` its own models and pictures (made by kestrel-gnd's `tools/mods2/make_worlds.py`).

A mod cannot see trees, wires or people. Fly where it is safe and allowed.

MIT licence (`LICENSE`).
