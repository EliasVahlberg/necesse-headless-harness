# Changelog

All notable changes to Necesse Headless Harness are documented here. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); the project
uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

It is a test harness for Necesse mods: it starts a real dedicated server and
drives it from scenario files or from pytest, with a synthetic player, so a
mod's containers and world behaviour can be asserted with nobody playing. The
Python client and the jar are released together and check each other's protocol
version at handshake.

## [0.2.0]

The first tagged release. The jar has been versioned 0.1.0 throughout development;
it now targets Necesse 1.4.0. The 1.4.0 move itself needed one test expectation
changed and no harness code: the world generator now puts the pinned seed's spawn
on a different tile.

### Added

- **Time is granted rather than waited for.** Game time is detached from the wall
  clock by default: a test asks for ticks and the server spends them, so a
  two-second settle is a handful of milliseconds and a suite does not pay for
  idle waiting.
- **A verb for terrain.** `tile` force-writes one terrain cell by string ID and
  reports what it replaced, so a scenario can build the ground it needs.
- **Worlds from a pinned seed**, so every run generates the same world and a
  layout recorded in one run means the same thing in the next.
- **`load` and `unload` for levels and regions**, with a switch for the engine's
  own sweeps, so what happens when a region is not in memory can be tested.
- **A restart from the Python client.** `restart()` stops the server on the world
  it is running, boots it again on the same world and reconnects the player, so
  what a test asserts afterwards is read from disk rather than from memory.
- **Bridges ship inside a consumer's released jar** as resources rather than as
  classes, so a mod can carry harness-aware code without failing to load for
  players who do not have the harness. One jar, tested as shipped.
- **The harness can wake inside a game client** with `-harness`, for building a
  scene to look at by hand.

### Changed

- **`NECESSE_APPDATA` is honoured end to end.** The client read it while the
  server still wrote to the default directory, so the one directory checked was
  not the one written; both now pass `-datadir`. Two worktrees, two mods' suites
  or a sandboxed agent can therefore run at once.
- **Each boot takes a free port.** The harness never uses the network -- stdin
  in, a reply file out -- so a second server on the same machine no longer dies
  with a bind error. `HARNESS_PORT` pins one when a real client has to attach.
- **Server logs are kept per boot, outside the system temporary directory**, so
  the log of a failure is still there afterwards.

### Fixed

- The synthetic client is no longer kicked for never sending packets, and the
  headless player now spawns at all, which it did not, so no container ticked.
- A craft that a container refused no longer blames the ingredients.
- An unrecognised command fails instead of being ignored, and a scenario that
  asserts nothing fails rather than passing quietly.
- `place`, `break` and `clear` go through the engine's own placement and removal
  paths rather than writing tiles directly.

### Known issues

- `make scenarios` and `make persistence` reference scenario files that do not exist in this
  repository -- only `selfcheck.txt` does. The Python suite is the working route.

The generic verbs are listed in [README.md](README.md#verbs); a consumer registers
its own on top of them, and `hello` reports whichever vocabulary is installed.
