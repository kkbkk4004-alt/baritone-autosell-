# Baritone AutoSell

A client-side Fabric addon for [Baritone](https://github.com/cabaletta/baritone). You pick which items
count as "sellable"; when your inventory fills up, the addon pauses Baritone, sells those items with your
server's sell command, then resumes Baritone. Typical use: leave Baritone mining and never come back to a
full inventory.

**Targets:** Minecraft 1.21.6 / 1.21.7 / 1.21.8, Fabric, Baritone 1.15.0, Java 21.
Baritone is optional at runtime - without it the addon still sells, it just has nothing to pause.

> Note: the source has not been compiled yet (it was written without access to Minecraft's jars).
> If the build complains about a method name, the likeliest spots are listed under "If it doesn't compile".

## Build

1. Download `baritone-api-fabric-1.15.0.jar` from <https://github.com/cabaletta/baritone/releases/tag/v1.15.0>
   and put it in `libs/` (create the folder).
2. Generate the Gradle wrapper once: `gradle wrapper --gradle-version 9.4.0` (or just import the folder
   into IntelliJ IDEA, which sets Gradle up for you).
3. `./gradlew build` - the mod jar is `build/libs/baritone-autosell-1.0.0.jar`.

## Install

Put these in your `mods` folder: Fabric API, Baritone (`baritone-standalone-fabric-1.15.0.jar`, or a client
that bundles it), and `baritone-autosell-1.0.0.jar`.

## Use

Everything is a client-side command, typed in chat (never sent to the server):

| Command | What it does |
|---|---|
| `/autosell add <item>` | Add an item (tab-completes), e.g. `/autosell add cobblestone` |
| `/autosell addheld` | Add the item in your hand |
| `/autosell remove <item>` / `clear` / `list` | Manage the selection |
| `/autosell toggle` | Turn automatic selling on/off |
| `/autosell now` / `stop` | Sell right now / abort a running pass |
| `/autosell command <template>` | The sell command. Default `sell hand`. Placeholders: `{item}` `{id}` `{count}`, e.g. `sell {item} {count}` |
| `/autosell hotbar <1-9>` | Hotbar slot used for selling (default 9 - keep it free of important items) |
| `/autosell trigger <n>` | Start when you have `n` or fewer free slots (default 2) |
| `/autosell delay <ticks>` | Pause between actions (default 8 = 0.4 s). Raise it if the server kicks you for spam |
| `/autosell cooldown <seconds>` | Minimum gap between automatic passes (default 5) |
| `/autosell pausebaritone <true/false>` | Pause Baritone while selling (default true) |
| `/autosell held <true/false>` | Move the stack to the hotbar first. Turn off if your sell command doesn't use the held item |
| `/autosell` | Show status |

Settings are saved in `config/baritone-autosell.json`.

## How a pass works

1. Inventory is down to the trigger number of free slots (or you ran `/autosell now`), and no GUI is open.
2. If Baritone is busy (mining, farming, building, pathing...), it is paused.
3. For each selected stack: swap it into the sell hotbar slot, select it, send the sell command, wait, check
   it actually left your inventory, swap your hotbar item back.
4. Restore your original hotbar selection and resume Baritone.

Safeguards: nothing happens while a screen/chat is open; the command is only sent if the held item is still
the one picked; stacks the server refuses to buy are skipped for the rest of the pass; after 3 passes in a
row that sell nothing, automatic selling switches itself off.

## Limits

- It uses a **chat command** (`/sell hand` style). Selling through a shop GUI is not supported.
- If you had manually paused Baritone and a pass starts, it will be resumed at the end of the pass.
- Servers often rate-limit commands or ban automation - check the rules before leaving this running.

## If it doesn't compile

- `Inventory#getSelectedSlot()` / `setSelectedSlot(int)` (added in 1.21.5; older versions use the `selected` field)
- `MultiPlayerGameMode#handleInventoryMouseClick(...)` and `ClientPacketListener#sendCommand(String)`
- Baritone: `IBaritone#getCommandManager().execute("pause")` and the `get*Process().isActive()` calls in `BaritoneBridge`

## Other Minecraft versions

For 1.21.9-1.21.11 use the matching Baritone build and Fabric API; the Minecraft calls used here should need
few or no changes. For 26.1+ (unobfuscated), change the Loom plugin id to
`net.fabricmc.fabric-loom`, drop the `mappings` line and `mod*` configurations (use `implementation`), and
rename `ResourceLocation` to `Identifier`.
