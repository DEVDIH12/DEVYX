# DEVYX

**A multithreaded Minecraft 26.2 server by [DEVDIH12](https://github.com/DEVDIH12).**

DEVYX runs separate parts of your world on separate CPU threads, sets its thread counts for your computer, adjusts
chunk threads while running, watches the server's health and loads ordinary Bukkit, Spigot and Paper plugins in a
compatibility mode.

### [⬇ Download the latest version](https://github.com/DEVDIH12/DEVYX/releases/latest)

Looking for Minecraft 1.21.11? Use [DEVYX for 1.21.11](https://github.com/DEVDIH12/DEVYX-1.21.11).

> **DEVYX is young software. Back up your worlds and try it on a copy first.** Not every plugin will work.

## Contents

- [Best sides](#best-sides)
- [All features](#all-features)
- [New in 0.3.0](#new-in-030)
- [How to use it](#how-to-use-it)
- [How it works](#how-it-works)
- [Speed](#speed)
- [DEVYX, Paper and Folia](#devyx-paper-and-folia)
- [Plugins](#plugins)
- [For plugin developers](#for-plugin-developers)
- [All settings](#all-settings)
- [Troubleshooting](#troubleshooting)
- [Tests](#tests)
- [Limitations](#limitations)
- [Credits and licence](#credits-and-licence)

## Best sides

| | |
|---|---|
| 🚀 **Uses more of your CPU** | Separate areas of the world tick on separate threads, and chunks are generated in parallel |
| 🧠 **Sets itself up** | Thread counts are chosen from your processor. No tuning needed |
| 🔄 **Adjusts while running** | Chunk threads are added when there is work and removed when memory or CPU is short |
| 🔌 **Loads ordinary plugins** | Bukkit, Spigot and Paper plugins load in compatibility mode, on by default |
| 🌍 **Worlds while running** | Plugins can create and unload worlds, within the [limits](#plugins) |
| 📋 **Scoreboards** | Plugins can make their own scoreboards and teams (`dummy` objectives) |
| 👥 **Help for crowds** | Experimental helper threads for large groups of mobs and players in one place |
| 🔍 **Shows everything** | `/devyx` reports TPS, tick times, regions, CPU, memory, network and plugin errors |
| 🛡 **Warns early** | Deadlocks, full memory and long garbage collection pauses are logged |
| 🔒 **Protects the world** | Unsafe changes from the wrong thread are moved to the right one or rejected |
| 🔔 **Update notice** | A new version shows in red in the console with a link. Nothing is downloaded by itself |
| ⚙ **Your choice** | Every DEVYX default can be changed in one settings file |

## All features

**Performance**

- Region threading: independent areas of the world tick at the same time
- A separate global region for time, weather and console commands
- Parallel chunk generation, loading and saving
- Automatic thread budget based on physical processor cores
- Six profiles: `BALANCED`, `PERFORMANCE`, `CHUNK_GENERATION`, `LOW_MEMORY`, `HIGH_PLAYER_COUNT`, `CUSTOM`
- Dynamic chunk worker threads
- Experimental parallel push search for crowds of mobs and players
- Lighter view and simulation distance on a new server, lower again on small processors

**Plugins**

- Folia plugins (`folia-supported: true`) load normally
- Compatibility mode for other Bukkit, Spigot and Paper plugins: `all`, `listed` or `off`
- The old Bukkit scheduler and the old `teleport` work for those plugins
- Common wrong-thread changes are moved to the thread that owns the target
- Compatibility plugins' events, commands and tasks run one at a time (can be turned off)
- Optional reading of blocks and some player values from the wrong thread (off by default)
- Runtime world creation and unloading
- Custom scoreboards, and new teams and objectives on the main scoreboard
- Server TPS and tick time can be asked from background tasks
- Part of the Purpur API
- Error count for each compatibility plugin

**Monitoring**

- 12 `/devyx` commands with tab completion
- Tick time average, p95, p99 and maximum
- CPU load per server, system and processor, and per thread group
- Memory and garbage collection pause tracking
- Network connections, latency and packet rates
- JSON diagnostic report with a thread dump
- Advice command that never changes settings
- Deadlock detection and memory warnings
- Update check against this repository

**Fixes**

- The ender dragon fight far from the world centre

## New in 0.3.0

| Feature | How it behaves |
|---|---|
| Create and unload worlds while running | From console commands and global tasks. A world unloads only when none of its chunks are loaded |
| New teams and objectives on the main scoreboard | `dummy` objectives only |
| More changes moved to the right thread | Health, damage, potion effects, game mode, food, experience, flight, removing entities and more |
| Update notice | A newer release is shown in **red** in the console, with a link to this repository |
| `unsafe-reads`, **off** by default | Plugins may read blocks in loaded chunks and a few player values from the wrong thread |
| `parallel-push`, **on** by default | Experimental helper threads for [crowds](#crowds-of-mobs-and-players-experimental) |
| Small processors (4 threads or fewer) | A new server starts with view distance 6 and simulation distance 4 |

**What can go wrong**

- The server can **crash or freeze**.
- Worlds can be **damaged**, and blocks, items, entities or scoreboard data can be **lost**. World unloading and
  `parallel-push` are the newest and riskiest parts.
- With `unsafe-reads` on, a plugin can read **old or half-changed data** and then do the wrong thing.
- Moved changes happen a moment later, so some plugins behave differently.

## How to use it

### 1. What you need

- **Java 25**
- Internet access on the first start (Mojang's server files are downloaded)
- Enough memory for your server. Leave some for the operating system

### 2. First start

1. Make an empty folder, for example `my-server`.
2. Download `devyx-server.jar` from [Releases](https://github.com/DEVDIH12/DEVYX/releases/latest) into it.
3. Open a terminal in that folder and run:

```
java -Xms4G -Xmx8G -jar devyx-server.jar --nogui
```

4. The server stops and creates `eula.txt`. Read the [Minecraft EULA](https://aka.ms/MinecraftEULA), set
   `eula=true`, and run the same command again.
5. Join from Minecraft 26.2 at your server's address.

`-Xms4G` is the starting memory and `-Xmx8G` the most it may use. Change both to fit your computer.

To stop the server safely, type `stop` in the console.

### 3. Files you will use

| File or folder | What it is |
|---|---|
| `config/devyx.yml` | DEVYX settings |
| `server.properties` | normal server settings (port, view distance, whitelist and so on) |
| `config/paper-global.yml` | Paper settings, including fixed thread counts |
| `plugins/` | put plugin JARs here |
| `logs/` | console history |
| `devyx-reports/` | diagnostic reports |

Restart the server after changing a settings file.

### 4. Add plugins

1. Stop the server and back it up.
2. Put the plugin JAR in `plugins/`.
3. Start the server and read the console. Plugins in compatibility mode get a warning.
4. Run `/devyx plugins` now and then to see their error counts.

Add plugins **one at a time**, so you know which one causes a problem. `/reload` is not available; restart instead.

To allow only the plugins you choose:

```yaml
plugins:
  compatibility-mode: listed
  allow: [FirstPluginName, SecondPluginName]
```

To load only plugins made for region threading, use `compatibility-mode: off`.

### 5. Commands

For the console and operators (permission `devyx.command`).

| Command | Shows |
|---|---|
| `/devyx` or `/devyx status` | players, regions, lowest TPS, global region, CPU, memory |
| `/devyx version` | version, author and update status |
| `/devyx cpu` | processor cores and load |
| `/devyx threads` | thread counts, CPU use per thread group, last chunk worker change |
| `/devyx regions` | the 10 busiest regions |
| `/devyx chunks` | loaded chunks, generation and load rates |
| `/devyx memory` | memory use and garbage collection pauses |
| `/devyx network` | connections, latency and packet rates |
| `/devyx profiler` | average, p95, p99 and maximum tick time over one minute |
| `/devyx plugins` | compatibility plugins and their errors |
| `/devyx diagnostics` | writes a full report to `devyx-reports/` (check it before sharing) |
| `/devyx optimize` | advice from current measurements; changes nothing |

The usual commands such as `/tps` also work. Some vanilla commands, for example `/scoreboard`, `/team`, `/data` and
`/reload`, are not available on a region-threaded server.

### 6. Find the cause of lag

Run `/devyx regions`. Each line looks like this:

```
world @ <x>,<z>: <TPS> TPS, <load> utilisation, <time> MSPT, chunks <n>, players <n>, entities <n>
```

| Value | Meaning |
|---|---|
| TPS | ticks per second. 20 is perfect |
| MSPT | milliseconds per tick. Above 50 means the region cannot keep 20 TPS |
| utilisation | how much of the tick time is used. Near or above 100% means overloaded |
| `<x>,<z>` | where the region is, so you can go and look |

- **One region is slow:** reduce the mobs, machines or players there. More threads will not help one region.
- **Many regions are slow and the CPU has room:** try the `PERFORMANCE` profile.
- **Memory warnings:** give more memory, or lower view and simulation distance.
- **Not sure:** run `/devyx optimize`.

### 7. Pick a profile

Set `profile:` in `config/devyx.yml`. Example for a 6-core processor without hyper-threading:

| Profile | Chunk workers at start | Tick threads | Use it for |
|---|---|---|---|
| `BALANCED` (default) | 3 | 2 | most servers |
| `PERFORMANCE` | 2 | 3 | several busy areas |
| `CHUNK_GENERATION` | 3 | 2 | exploring and pre-generating |
| `HIGH_PLAYER_COUNT` | 1 | 4 | many players spread far apart |
| `LOW_MEMORY` | 1 | 1 | small computers (chunk workers do not grow) |
| `CUSTOM` | your `threads.chunk-workers` | your `threads.tick` | your own numbers |

### 8. Update

Stop the server, **back up**, replace `devyx-server.jar`, and start again. Your `config/devyx.yml` keeps its values.
Settings it does not contain use the new defaults, so coming from 0.1.0 `parallel-push` is **on** unless you add:

```yaml
experimental:
  parallel-push: false
```

To go back, stop the server and restore your backup.

## How it works

### Regions: many threads instead of one

A normal Minecraft server does most of its work on one main thread, 20 times per second (a "tick"). When that thread
is full, the whole server lags.

DEVYX divides loaded chunks into **regions**: groups of chunks far enough apart not to affect each other. Each region
has its own tick loop, and several regions can tick **at the same time** on different threads. A separate **global
region** handles things shared by the whole server. Regions are merged and split automatically as players move.

- Players spread over distant areas share the work between CPU cores.
- Many players in **one** place still form **one** region, whose game logic runs on one thread.

### Thread counts

At startup DEVYX counts your processor's physical cores and keeps one free for the operating system:

*core budget* = cores - 1 (at least 1)

The profile decides how the budget is split between **chunk workers** (they generate, load and save the world) and
**region tick threads**. Thread counts you set in `config/paper-global.yml` always take priority.

### Dynamic chunk workers

Every 2 seconds DEVYX measures how busy the chunk workers are. One thread is changed at a time.

- Busy for two measurements while the processor still has room: **one is added**.
- Memory pressure, or a busy processor while a region is struggling: **one is removed**.
- Idle for a while above the starting number: **one is removed**.

Tick threads are set only at startup.

### Monitor and watchdog

One background thread reads TPS, tick times, CPU, memory and chunk rates. It does not change the world. It warns
about deadlocked threads, memory that stays full after garbage collection, and long garbage collection pauses.
Stalled ticks are reported with stack traces.

### Thread safety

Each part of the world may only be changed by the thread that owns it. The server checks this and rejects unsafe
access, which protects your world from two threads changing the same thing at once.

### Compatibility mode

Older plugins expect one main thread. For them DEVYX:

1. gives them the old scheduler and sends each sync task to the region it belongs to;
2. notices common changes made from the wrong thread and runs them a moment later on the right one;
3. runs their events, commands and sync tasks one at a time;
4. counts their errors so you can find the faulty one.

This helps many calls, but it cannot make every plugin safe.

### Crowds of mobs and players (experimental)

When many mobs or players stand together, time goes into each one searching for who it pushes. In regions with at
least 200 mobs and players, helper threads do those searches before the region thread moves anything. The region
thread still applies every change itself. For players this search is only a **small part** of their cost: handling
their actions and sending them what happens around them still runs on one thread.

### Update check

At startup DEVYX asks GitHub once whether a newer release exists and prints the answer. A newer one is shown in red
with a link. It **never downloads or installs anything**.

### First-start values

| Setting in `server.properties` | DEVYX | Usual value |
|---|---|---|
| `view-distance` | 8 | 10 |
| `simulation-distance` | 6 | 10 |

On processors with 4 threads or fewer a new server starts with 6 and 4. Lower values mean less work, but players see
less far, and farms and mobs far from players stop sooner. An existing server keeps its values.

## Speed

Measured on one PC: Intel Core i5-8500 (6 cores), 7.8 GB RAM, Windows 10, Java 25, 2 GB server memory, **no
players**. Your results will differ.

### Chunk generation

3,249 chunks, median of three runs. Measured on an earlier DEVYX build with the same thread defaults.

| Server | Time | Chunks per second |
|---|---|---|
| Folia 26.2 build 7, default settings | 124.9 s | 26.0 |
| **DEVYX, default settings** | **33.9 s** | **95.8** |
| Folia with its chunk workers set to 4 by hand | 32.2 s | 101.1 |

So DEVYX was about **3.7 times faster than Folia out of the box**. Folia tuned by hand was about 5% faster, with
overlapping results: the gain comes from DEVYX choosing good settings for you.

### Several busy areas

An artificial load on every tick in separate regions, on the same earlier build. It is not real gameplay.

| Load | Folia default, average TPS | DEVYX default, average TPS |
|---|---|---|
| 1 region, 30 ms per tick | 20.00 | 20.00 |
| 4 regions, 20 ms per tick | 12.43 | **20.00** |
| 8 regions, 20 ms per tick | 6.22 | **12.45** |

This comes from the second tick thread; Folia set to two tick threads should behave similarly (not measured).

### Crowds

2,000 test mobs in one place, `parallel-push` on compared with off. **No measurements with players are published.**

- In 7 of 8 comparisons the time per tick was clearly lower, typically by about a quarter to a third.
- **In 1 of 8 the server became much slower** (under 4 TPS). The cause is not known; other programs were running.
- In a comparison of over 12 million pushes, 5 were noticed one tick late or not at all.

If your server becomes slow or mobs or players behave strangely, turn `parallel-push` off and restart.

## DEVYX, Paper and Folia

| | Paper | Folia | DEVYX |
|---|---|---|---|
| Game ticking | one main thread | regions on several threads | regions on several threads |
| Plugins not made for region threading | run normally | refused | compatibility mode, with limits |
| Plugins create worlds while running | yes | no | yes, with limits |
| Plugin scoreboards and teams | yes | no | yes, `dummy` objectives |
| `/devyx` reports and advice | no | no | yes |
| Chunk workers adjust while running | no | no | yes |

If your plugins matter more than extra threads, Paper is the most compatible choice. DEVYX is for servers that want
region threading and still want to try ordinary plugins.

## Plugins

| Plugin | What happens |
|---|---|
| Made for region threading (`folia-supported: true`) | Loads normally |
| Any other Bukkit, Spigot or Paper plugin | Loads in **compatibility mode** with a console warning |

**Not every plugin will work.** A plugin that was not made for several threads can fail, or even damage data.

| Plugin does this | DEVYX |
|---|---|
| Uses the old Bukkit scheduler | Works |
| Uses the old `teleport` | Works, possibly a moment later |
| Changes blocks from the wrong thread | Run a moment later by the owning region |
| Changes health, damage, effects, game mode, food, experience, flight, speed, velocity, name or glow, removes an entity or closes an inventory from the wrong thread | Run a moment later by the entity's region |
| Changes time, weather, game rules or forced chunks from the wrong thread | Run by the global region |
| Runs a command from the wrong thread | Run by the right region |
| Creates or unloads a world | From the global region or during server start; unloading needs all its chunks unloaded |
| Asks for server TPS or tick time in the background | Works |
| Creates scoreboards, or teams on the main one, with `dummy` objectives | Works in automated tests |
| Uses the Purpur API | Part of it works |

Moved calls work when made from a compatibility plugin's event, `plugin.yml` command, sync task or `onEnable`. The
plugin cannot see the result at once. Runtime worlds, plugin scoreboards and background TPS are available while at
least one plugin runs in compatibility mode.

Still **not** working:

- Reading from the wrong thread (unless `unsafe-reads` is on, and then only some reads)
- Many other changes from the wrong thread, for example to inventory contents
- Wrong-thread changes from async tasks
- Creating a world from a region thread, such as a command typed by a player
- Objectives other than `dummy`

A world made by a plugin must be created again on every start, as on Paper.

### Purpur API

Plugins built against the Purpur API can load. **DEVYX is not Purpur:** Purpur's gameplay features and `purpur.yml`
are not included.

| Purpur API | In DEVYX |
|---|---|
| Chat colour, material and item helper methods, extra enum constants | Work |
| Server name, language, local difficulty | Work |
| Lag check, death screen, idle timer, daylight check | Work |
| Entity fire immunity; item cactus, explosion and lightning immunity | Work and are saved |
| Ridable mobs, AFK, golem and wither summoners and other gameplay switches | Report "off"; turning them on throws |
| Purpur events | Never fired |
| Furnace fuels, stored bees, offline player changes, recipe predicates | Not supported |

## For plugin developers

To support DEVYX properly, add `folia-supported: true` to your `plugin.yml` **only after** your code uses the region
schedulers:

```java
// Something at a place
getServer().getRegionScheduler().run(this, location, task -> location.getBlock().setType(Material.STONE));

// Something with an entity or player
player.getScheduler().run(this, task -> player.setHealth(20.0), null);

// Server-wide things
getServer().getGlobalRegionScheduler().run(this, task -> world.setStorm(false));

// Slow work away from tick threads
getServer().getAsyncScheduler().runNow(this, task -> loadMyData());

// Moving players
player.teleportAsync(destination);
```

With that flag your plugin is treated as made for region threading: the old scheduler throws and wrong-thread calls
are not moved for it. Do not add the flag just to hide the warning.

## All settings

`config/devyx.yml` is created on the first start. Restart after editing. Mistakes are reported in the console.

```yaml
profile: BALANCED
cpu:
  reserved-cores: 1
  max-chunk-workers: auto
chunks:
  dynamic-workers: true
threads:
  tick: auto
  chunk-workers: auto
monitor:
  interval-seconds: 2
watchdog:
  heap-warn-percent: 85
  gc-pause-warn-millis: 500
  deadlock-detection: true
plugins:
  compatibility-mode: all
  allow: []
  serialize: true
  unsafe-reads: false
updates:
  check: true
experimental:
  parallel-push: true
```

| Setting | Default | Meaning |
|---|---|---|
| `profile` | `BALANCED` | how threads are shared |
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
| `plugins.unsafe-reads` | `false` | allow some reads from the wrong thread (risky) |
| `updates.check` | `true` | check this repository for a new release at startup |
| `experimental.parallel-push` | `true` | helper threads for crowds |

## Troubleshooting

| Problem | Try this |
|---|---|
| The server stops right away on the first start | Set `eula=true` in `eula.txt` |
| `UnsupportedClassVersionError` or Java errors | Install Java 25 and check `java -version` |
| "Failed to bind to port" | Another server is running, or change `server-port` |
| A plugin throws thread errors | Check for an update or a Folia version of the plugin. `unsafe-reads: true` helps only some reads and is risky |
| Plugins act wrongly | Remove them one at a time to find the cause |
| Lag in one crowded place | Run `/devyx regions`; reduce load there; compare with `parallel-push: false` |
| A "Failed to deliver packet" warning when someone disconnects | Usually harmless: the connection closed first |
| You want to report a problem | Run `/devyx diagnostics`, remove private information, then attach the report |

## Tests

Automated tests on Windows 10, Intel Core i5-8500, Java 25:

- 64 unit tests
- Server start, `/devyx` commands, `/tps` and a clean stop
- Schedulers, thread safety checks and both plugin formats
- Compatibility mode with test plugins, including moved calls, optional reads, creating and unloading worlds, the main
  scoreboard changed by four threads at once, and part of the Purpur API
- Four distant areas generating chunks at once, then a restart that checks saved data
- All profiles' thread counts and first-start values
- An ender dragon far from the world centre in all its phases
- A crowd of 2,000 test mobs with `parallel-push`

The automated tests used test plugins and test mobs, not real players or third-party plugins. The author reports that
their own further server tests completed successfully; no measurements from them are published. Linux and long running
servers are not covered by the automated tests.

## Limitations

- Young software; keep backups.
- No particular third-party plugin is promised to work.
- The game logic of one busy region runs on one thread.
- Uses more processor power than a server with fewer threads.
- No custom engine for networking or chunk prediction.

## Credits and licence

DEVYX is developed by [DEVDIH12](https://github.com/DEVDIH12). It is built on
[Folia](https://github.com/PaperMC/Folia) and [Paper](https://github.com/PaperMC/Paper) by PaperMC and their
contributors, which include work from Spigot and CraftBukkit. Region threading and the chunk system come from those
projects. Parts of the plugin API come from [Purpur](https://github.com/PurpurMC/Purpur) (MIT licence, see
`PURPUR-LICENSE`).

DEVYX is licensed under the **GNU General Public License v3.0** (see `LICENSE`). The source code of each release is
attached to it as `devyx-source.zip`.

DEVYX is not affiliated with PaperMC, Purpur, Mojang or Microsoft.
