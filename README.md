# POIs and Raid-Bosses

*Admin-placed Points of Interest that trigger sacrifice-driven raids and boss fights, for NeoForge and Forge 1.21.1.*

POIs and Raid-Bosses lets a server admin bind a **Point of Interest** to any block in the world. A player walks up, right-clicks it, sacrifices a configured key item, and a timed raid or a boss fight erupts around the spot. Survive the clock, or slay the boss, and the loot drops. A third mode, GUARD, skips the sacrifice entirely: a boss and a ring of minions stand watch over the ground and roam it until someone kills the champion.

Everything is data-driven through commands, so a single install can host anything from a "survive fifteen seconds" altar to a named raid boss with a Warden-style emergence and a last-hit steal rule. The mod is fully server-authoritative, with no required dependencies beyond vanilla.

## The Hidden Threat

Enemy numbers are deliberately secret. The player who triggers a raid sees a challenge, a sacrifice cost, and a threat level of UNKNOWN, then has to keep themselves alive and inside the radius while waves respawn. Enemy counts never travel to the client, so the "hidden threat" is hidden by construction; there is no way to peek at how many are coming.

Their party's whole job is to protect the triggerer, because a raid fails the instant that player dies, logs off, or leaves the area.

## The Three Raid Modes

### TIMER (default)

Sacrifice the key item and a red boss bar appears showing the POI name and a countdown (`m:ss`), draining as the clock runs. Enemies are a live headcount: every interval the raid tops the pool back up to its target count, so the same threat keeps coming back. Win by having the triggerer stay alive and in radius until the timer hits zero. Rewards go straight to that player's inventory; any overflow pops out of the POI block.

### BOSS

Sacrifice starts a pre-spawn countdown on a yellow bar (default label "Boss Spawns in:", with a configurable length) so others can intercept and the challenger can reposition. The boss then **emerges** Warden-style: it rises out of the ground over roughly two seconds with the Warden emerge roar and block-dig particles, invulnerable and frozen during the rise so it cannot be cheesed or suffocated. The bar turns purple and tracks the boss's health. Killing the boss wins; there is no timer.

The enemy pool becomes minions that respawn to their headcount until the boss dies (set the count to zero for a boss with no minions). The boss is leashed to the radius and teleports home if it strays too far.

### GUARD

No sacrifice, no triggerer, no timer. Whenever the POI's chunk is loaded, a boss and a ring of minions auto-spawn around the block, roam the area, and stand watch. Slay the boss and the slayer takes the loot; the guardians then re-arm after the cooldown. The guardians are persistent world entities, so a chunk reload or server restart adopts the existing champion rather than duplicating it. Right-clicking a GUARD POI shows its description only.

## Win, Fail, and Rewards

- **Fail conditions (TIMER and BOSS):** the triggerer dies, disconnects, or leaves the radius. Spawned enemies despawn and no reward drops, so the party must keep the triggerer alive and in-bounds.
- **Last-hit / steal rule:** with the last-hit option on, whoever lands the killing blow on a boss becomes the loot recipient, so a rival can steal the spoils. A non-player kill (a stray mob) always falls back to the triggerer. In GUARD mode the slayer always takes the loot.
- **Reward modes:** `all` hands over every reward stack; `one` gives exactly one, guaranteed (the player picks which before starting); `chance` gambles for one, where each reward and a "miss" are equally likely, so the winner may leave with nothing.
- **Victory feedback:** a per-POI victory message, a challenge-complete sound at the POI, and a server-wide announcement on both trigger and win. Announcements can show as plain chat or as a big on-screen title.

## How Players Interact

The mod ships no keybinds. All player interaction happens through the world and one screen.

| Action | How |
|---|---|
| Open a POI | Right-click the bound block (main hand) |
| Start the challenge | Press **Start Challenge** in the screen (greyed out unless you hold the sacrifice item) |
| Pick a reward | In ONE reward mode, select which reward before starting |
| View rewards | Toggle the reward list in the screen |
| Exit | Close the screen |
| GUARD POIs | Right-clicking shows info only; the guardians auto-spawn, there is no manual start |

The screen is plain text and buttons: the POI name, a flavor challenge line, the sacrifice required (checked live against your hand), a reward preview you can toggle, and that all-important threat level of UNKNOWN.

## For Server Admins

### Binding a POI

An admin binds a POI to a block with `/poi create <name>` while looking at it. Each POI stores its own position, dimension, spawn radius, timing, sacrifice item, reward table, enemy pool, and mode. POIs live in the world's save data, so they travel with the world and survive config edits and restarts. The bound block is made indestructible: both tool breaking and explosion damage are cancelled on it.

### The Three Item Fields

A POI keeps three distinct item concepts, deliberately separated:

- **Sacrifice:** the single key item consumed from the player's hand to start a raid (a Nether Star by default).
- **Challenge items:** a display-only line shown in the UI, purely for flavor. There is no "produce these items" success check; the win condition is always survive or slay.
- **Rewards:** the loot paid out on a win.

### Cooldown

Each POI enforces a per-player retrigger cooldown in real wall-clock seconds (default one day), stored on the POI so it survives restarts and downtime. In GUARD mode the same value is reused as the guardians' re-arm delay after they are slain. The cooldown is armed the moment a raid starts.

### Commands

The root is `/poi`, available to ops only (permission level 2). Item and entity arguments use vanilla tab-completion and validation. Every `set` segment also accepts `clear`, which resets only that field on only the named POI.

| Command | What it does |
|---|---|
| `/poi create <name>` | Bind a new POI to the block you are looking at (within 6 blocks) |
| `/poi delete <name>` | Remove the POI and cancel any raid it is running |
| `/poi list` | List every POI: name, position, dimension |
| `/poi info <name>` | Show one POI's full config in chat |
| `/poi set <name> radius <h> <v>` | Spawn and leash box around the block, in blocks |
| `/poi set <name> duration <seconds>` | Raid length before rewards drop (TIMER) |
| `/poi set <name> interval <seconds>` | Seconds between enemy top-up waves |
| `/poi set <name> enemies <count>` | Enemies kept alive at once (hidden from players) |
| `/poi set <name> sacrifice <item>` | The key item consumed to start the raid |
| `/poi set <name> items <item>:<n>,...` | Display-only challenge line shown in the UI |
| `/poi set <name> reward <item> <count>` | Add one reward stack; `reward clear` wipes the table |
| `/poi set <name> enemy <entityId>` | Add an enemy type to the pool; `enemy clear` empties it |
| `/poi set <name> cooldown <seconds>` | Per-player retrigger cooldown, real-world seconds |
| `/poi set <name> message <text...>` | Chat line shown when a player opens the POI |
| `/poi set <name> victory <text...>` | Line broadcast on a win (blank falls back to "&lt;name&gt; conquered!") |
| `/poi set <name> rewardmode <all\|one\|chance>` | How rewards pay out |
| `/poi set <name> mode <timer\|boss\|guard>` | Win condition and behavior |
| `/poi set <name> boss <entityId>` | Boss mob for BOSS/GUARD mode (default `minecraft:ravager`) |
| `/poi set <name> bossname <text...>` | Custom boss display and boss-bar name (blank = POI name) |
| `/poi set <name> bossdelay <seconds>` | Countdown before the boss emerges (default 10) |
| `/poi set <name> spawnmessage <text...>` | Countdown bar label (default "Boss Spawns in:") |
| `/poi set <name> lasthit <on\|off>` | If on, the killing blow takes the loot |

The `items` field takes a comma-separated `item:amount` spec, for example `/poi set altar items minecraft:diamond:5,minecraft:emerald:2`. The default enemy pool always contains one zombie, so for a creeper-only raid run `enemy clear` first, then `enemy minecraft:creeper`.

### Configuration Defaults

Global defaults that new POIs inherit live in `config/poiraids-common.toml` (server-authoritative). Per-POI values are set with `/poi set`, not here.

| Key | Default | Range | What it does |
|---|---|---|---|
| `duration_seconds` | 15 | 1 to 3600 | Default raid length for a fresh POI (TIMER) |
| `interval_seconds` | 3 | 1 to 600 | Default seconds between enemy top-up waves |
| `enemy_count` | 8 | 0 to 1000 | Default enemies kept alive at once |
| `radius_horizontal` | 16 | 1 to 256 | Default horizontal spawn and leash radius |
| `radius_vertical` | 8 | 1 to 256 | Default vertical spawn and leash radius |
| `cooldown_seconds` | 86400 | 0 to 31536000 | Default per-player cooldown, in real seconds (1h = 3600, 1d = 86400, 1w = 604800) |

Announcements can be broadcast to the whole server and, optionally, shown as an on-screen title.

## Compatibility

Vanilla-only, with no required or soft dependencies. Any vanilla or modded entity id works as an enemy or a boss, validated by the entity-type argument. POI blocks are made indestructible by cancelling break and explosion events.

## Supported Versions

| Loader | Minecraft | Mod version |
|---|---|---|
| NeoForge | 1.21.1 | 1.1.1 |
| Forge | 1.21.1 | 1.1.1 |

The two loaders are incompatible: install the NeoForge build on a NeoForge instance and the Forge build on a Forge instance. Both come from the same logic; only the loader glue (events, config binding, networking, entrypoint) differs.

## Available on CurseForge

Find POIs and Raid-Bosses, along with the rest of barunn's mods, on CurseForge:

**https://www.curseforge.com/members/barunn/projects**
