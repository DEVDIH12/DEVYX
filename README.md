# DEVYX

**A multithreaded Minecraft 26.2 server by [DEVDIH12](https://github.com/DEVDIH12).**

DEVYX runs separate parts of your world on separate CPU threads, sets its thread counts for your computer, watches the
server while it runs, and can load ordinary Bukkit, Spigot and Paper plugins in a compatibility mode.

> **Early version (0.1.0). Back up your worlds.** DEVYX has been tested with automated test plugins on one Windows PC.
> It has **not** been tested with connected players or with third-party plugins.

## Beta 0.2.0 (for testing only)

[**Download 0.2.0-beta**](https://github.com/DEVDIH12/DEVYX/releases/tag/v0.2.0-beta). The main download is still the
earlier release, 0.1.0.

**New in the beta**

| Feature | How it behaves |
|---|---|
| Create and unload worlds while running | From console commands and global tasks. A world unloads only when none of its chunks are loaded |
| New teams and objectives on the main scoreboard | `dummy` objectives only |
| More changes moved to the right thread | Health, damage, potion effects, game mode, food, experience, flight, removing entities and more |
| `unsafe-reads` setting, **off** by default | Plugins may read blocks in loaded chunks and a few player values from the wrong thread |
| Small processors (4 threads or fewer) | A new server starts with view distance 6 and simulation distance 4 |

**What can happen with a beta**

- The server can **crash or freeze**.
- Worlds can be **damaged**, and blocks, items, entities or scoreboard data can be **lost**. World unloading is the
  newest and riskiest part.
- With `unsafe-reads` on, a plugin can read **old or half-changed data** and then do the wrong thing.
- Moved changes happen a moment later, so some plugins behave differently.
- It has **not been tested with connected players or with third-party plugins**.

**Tested** on one Windows PC with 63 unit tests and automated test plugins, including creating and unloading worlds, the main
scoreboard changed by four threads at once, a restart, and all thread profiles.

**Test it on a copy of your server.** To go back to 0.1.0, stop the server and restore your backup.

Players gathered in one place still share one thread; the beta does not change that.

## Contents

- [Download and start](#download-and-start)
- [Best sides](#best-sides)
- [How it works](#how-it-works)
- [Speed](#speed)
- [Plugins](#plugins)
- [Commands](#commands)
- [Settings](#settings)
- [Updates](#updates)
- [Tests that were run](#tests-that-were-run)
- [Limitations](#limitations)
- [Credits and licence](#credits-and-licence)

## Download and start

1. Install **Java 25**.
2. Download `devyx-server.jar` from [Releases](https://github.com/DEVDIH12/DEVYX/releases/latest).
3. Put it in an empty folder and run:

```
java -Xms4G -Xmx8G -jar devyx-server.jar --nogui
```

4. The first start stops until you set `eula=true` in `eula.txt`
   (the [Minecraft EULA](https://aka.ms/MinecraftEULA)). Start it again.

Change `4G` and `8G` to fit your computer. The first start needs internet access to download Mojang's server files.

## Best sides

| | |
|---|---|
| **Uses more of your CPU** | Separate areas of the world tick on separate threads, and chunks are generated in parallel |
| **No thread tuning needed** | Thread counts are chosen from your processor, and chunk threads are added or removed while running |
| **Ready on first start** | Plugin compatibility is on, and view and simulation distance start lower than usual |
| **Shows what the server is doing** | `/devyx` reports TPS, tick times, regions, CPU, memory, network and plugin errors |
| **Warns about trouble** | Deadlocks, high memory use and long garbage collection pauses are logged |
| **Loads ordinary plugins** | Bukkit, Spigot and Paper plugins can load, with the limits listed under [Plugins](#plugins) |
| **Your choice** | Every default can be changed in a settings file |

## How it works

### Regions: many threads instead of one

A normal Minecraft server does almost all of its work on one main thread, 20 times per second (a "tick"). When that
thread is full, the whole server lags.

DEVYX divides loaded chunks into **regions**: groups of chunks that are far enough apart not to affect each other.
Each region has its own tick loop, and several regions can tick **at the same time** on different threads. A separate
**global region** handles things shared by the whole server, such as time, weather and console commands. Regions are
merged and split automatically as players move.

What this means for you:

- Players spread over distant areas can share the work between CPU cores.
- Many players in **one** place still form **one** region, which runs on one thread.

### Thread counts

At startup DEVYX counts your processor's physical cores and keeps one free for the operating system:

*core budget* = cores - 1 (at least 1)

The default profile, `BALANCED`, gives about half of the budget to **chunk workers** (they generate, load and save the
world) and the rest to **region tick threads**. On a 6-core processor without hyper-threading this is 3 chunk workers
and 2 tick threads.

### Dynamic chunk workers

Every 2 seconds DEVYX measures how busy the chunk workers are.

- Busy for two measurements while the processor still has room: **one worker is added**.
- Memory pressure, or an overloaded processor while a region is struggling: **one worker is removed**.
- Idle for a while above the starting number: **one worker is removed**.

Tick threads are set only at startup.

### Monitor and watchdog

One background thread reads TPS, tick times, CPU, memory and chunk rates. It does not change the world. It warns in
the console about deadlocked threads, memory that stays full after garbage collection, and long garbage collection
pauses. Stalled ticks are reported with stack traces.

### Thread safety

Each part of the world may only be changed by the thread that owns it. The server checks this and rejects unsafe
access, which protects your world from two threads changing the same thing at once.

## Speed

DEVYX is built to use more of your processor:

- **Compared with Paper:** Paper ticks the game on one main thread. DEVYX ticks separate regions of the world at the
  same time on several threads, which helps servers whose players are spread over distant areas.
- **Compared with Folia's default settings:** DEVYX starts with at least as many chunk worker and tick threads, and
  more on some processors (on a 6-core processor without hyper-threading: 3 and 2 instead of 1 and 1). It then
  adjusts the chunk workers while running. Folia can be set to similar numbers by hand.
- **Where it does not help:** players gathered in one place share one region, which runs on one thread. On a small
  processor there is little to share.

No speed measurements are published for this release.

## Plugins

| Plugin | What happens |
|---|---|
| Made for region threading (`folia-supported: true`) | Loads normally |
| Any other Bukkit, Spigot or Paper plugin | Loads in **compatibility mode** with a console warning |

**Not every plugin will work.** A plugin that was not made for several threads can fail, or even damage data.

Compatibility mode provides:

| Plugin does this | DEVYX |
|---|---|
| Uses the old Bukkit scheduler | Works |
| Uses the old `teleport` | Works, possibly a moment later |
| Changes a block, runs a command, or changes time, weather or game rules from the wrong thread | Runs it a moment later on the right thread (beta) |
| Creates a world while the server starts | Works (beta) |
| Asks for server TPS in the background | Works |
| Creates its own scoreboards with `dummy` objectives | Works in tests, not seen by a real player |
| Uses the Purpur API | Part of it works; Purpur gameplay features and events do not |
| Several plugins running at once | Their events, commands and tasks run one at a time for safety |

Still **not** working in 0.1.0 (the [beta](#beta-020-for-testing-only) changes some of this):

- Reading blocks, and most player or entity changes, from the wrong thread
- Creating a world after the server has started, and unloading worlds
- New teams or objectives on the main scoreboard

To load only plugins made for region threading, set `compatibility-mode: off` in `config/devyx.yml`.

## Commands

For the console and operators (permission `devyx.command`).

| Command | Shows |
|---|---|
| `/devyx` or `/devyx status` | players, regions, lowest TPS, CPU, memory |
| `/devyx version` | version, author and update status |
| `/devyx cpu` | processor cores and load |
| `/devyx threads` | thread counts and CPU use per thread group |
| `/devyx regions` | the 10 busiest regions |
| `/devyx chunks` | chunk counts, generation and load rates |
| `/devyx memory` | memory use and garbage collection pauses |
| `/devyx network` | connections, latency and packet rates |
| `/devyx profiler` | average, p95, p99 and maximum tick time |
| `/devyx plugins` | compatibility plugins and their errors |
| `/devyx diagnostics` | writes a full report to `devyx-reports/` (check it before sharing) |
| `/devyx optimize` | advice from current measurements; changes nothing |

The usual server commands such as `/tps` also work. Some vanilla commands, for example `/scoreboard`, `/team`,
`/data` and `/reload`, are not available on a region-threaded server.

## Settings

### `config/devyx.yml`

Created on the first start. Restart after editing.

| Setting | Default | Meaning |
|---|---|---|
| `profile` | `BALANCED` | `BALANCED`, `PERFORMANCE`, `CHUNK_GENERATION`, `LOW_MEMORY`, `HIGH_PLAYER_COUNT` or `CUSTOM` |
| `cpu.reserved-cores` | `1` | cores kept free |
| `cpu.max-chunk-workers` | `auto` | upper limit of chunk workers |
| `chunks.dynamic-workers` | `true` | add and remove chunk workers while running |
| `threads.tick` | `auto` | tick threads, `CUSTOM` profile only |
| `threads.chunk-workers` | `auto` | chunk workers, `CUSTOM` profile only |
| `monitor.interval-seconds` | `2` | how often load is measured |
| `watchdog.heap-warn-percent` | `85` | memory warning level |
| `watchdog.gc-pause-warn-millis` | `500` | log pauses at least this long |
| `watchdog.deadlock-detection` | `true` | log deadlocked threads |
| `plugins.compatibility-mode` | `all` | `all`, `listed` or `off` |
| `plugins.allow` | `[]` | plugin names for `listed` |
| `plugins.serialize` | `true` | run compatibility plugins one at a time |
| `plugins.unsafe-reads` | `false` | beta only: allow some reads from the wrong thread |
| `updates.check` | `true` | check GitHub for a new release at startup |

### First-start values

| Setting in `server.properties` | DEVYX | Usual value |
|---|---|---|
| `view-distance` | 8 | 10 |
| `simulation-distance` | 6 | 10 |

Lower values mean less work for the server, but players see less far, and farms and mobs far from players stop
sooner. You can change both. Their effect has not been measured with players.

## Updates

At startup DEVYX asks GitHub whether a newer release exists and prints the answer in the console. It **never downloads
or installs anything**. Turn it off with `updates.check: false`.

## Tests that were run

On Windows 10, Intel Core i5-8500, Java 25.

On this release:

- 60 automated unit tests (settings, thread counts, worker scaling, statistics, plugin rules, update check)
- Server start, the `/devyx` commands, `/tps` and a clean stop

On the build just before the author line and update check were added:

- Schedulers, thread safety checks and both plugin formats
- Compatibility mode with test plugins, including moved calls, world creation, scoreboards and part of the Purpur API
- Four distant areas generating chunks at once, then a restart that checks saved data
- All profiles' thread counts
- An ender dragon far from the world centre in all its phases

Not tested: players, gameplay, third-party plugins, Linux, long running servers.
## Limitations

- Early version; keep backups.
- One busy region runs on one thread.
- Uses more processor power than a server with fewer threads.
- No custom engine for entities, networking or chunk prediction.

## Credits and licence

DEVYX is developed by [DEVDIH12](https://github.com/DEVDIH12). It is built on
[Folia](https://github.com/PaperMC/Folia) and [Paper](https://github.com/PaperMC/Paper) by PaperMC and their
contributors, which include work from Spigot and CraftBukkit. Region threading and the chunk system come from those
projects. Parts of the plugin API come from [Purpur](https://github.com/PurpurMC/Purpur) (MIT licence, see
`PURPUR-LICENSE`).

DEVYX is licensed under the **GNU General Public License v3.0** (see `LICENSE`). The source code of each release is
attached to it as `devyx-source.zip`.

DEVYX is not affiliated with PaperMC, Purpur, Mojang or Microsoft.
