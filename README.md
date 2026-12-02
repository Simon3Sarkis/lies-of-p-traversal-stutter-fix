# Lies of P - Shader & Traversal Stutter Fix

**Based on [Ishimura Patch](https://github.com/lukeman3000/ishimura-patch) by lukeman3000.**
This is a separate fork (its engine is called Glidepath), not Ishimura Patch and not an
official version of it. See [LICENSE](LICENSE) - Ishimura Patch's license, included
unchanged as it requires.

Unofficial fan-made fix. Not affiliated with or endorsed by NEOWIZ, Round8 Studio or
Epic Games.

Reduces the stutter in Lies of P (PC, DirectX 12, Unreal Engine 4), from the very first
launch: the shader compile hitches while playing and on loading screens, and the
hitches when the game creates hundreds of new GPU resources in one frame as it streams
in an area.

## Results (RTX 4090, Ryzen 9 9950X3D)

**0.5.0, cold first boot** (driver shader cache emptied, nothing recorded yet), loading
a save and playing the same route as the earlier cold test:

| | 0.4.x, stand-ins (cold) | 0.5.0 (cold) |
|---|---|---|
| Shader hitches while playing | about 0.7 s of waiting in all | none (no compile over 4 ms on a frame) |
| Loading-screen frames | 460-1,300 ms each | 70-100 ms |
| Pipelines handed to the game at once | about 1,900 | 10,395 |
| Worst frame once the area has loaded | 214 ms, 889 ms | 42 ms once, then 14-24 ms per 30 s |

The biggest area-loading frame (about 1,100 GPU resources made at once) went from 450 ms
to 120 ms; a few others of 100-175 ms while an area loads are mostly the game's own work
and remain.

Earlier (0.3.2), same area, after loading a save:

| | Shader compiles while playing | Hitches they caused |
|---|---|---|
| First session (recording) | 113 pipelines compiled by the driver, 2.4 s in total | 45-512 ms each |
| From the second session | the same 113 handed back at once, 1 ms in total | **none** |


Tested on one PC so far. Reports from other hardware are welcome - attach `glidepath.log`.

## Install

1. Download the latest release.
2. Copy `winmm.dll`, `glidepath.ini` and `glidepath_recipes.bin` into
   `Lies of P\LiesofP\Binaries\Win64\` (the folder with `LOP-Win64-Shipping.exe`).
3. Play. `glidepath.log` in the same folder shows what was applied.

The first loading screens are CPU-heavy: the game builds around 20,000 shader pipelines
there, and the fix builds the ones it can ahead of time alongside. That happens behind
the loading screens, not while playing.

**Uninstall:** delete `winmm.dll`, `glidepath.ini`, `glidepath_recipes.bin` and
`glidepath_pipelines.bin` from that folder, and `LiesofP\Saved\Config\WindowsNoEditor\Engine.ini` (the fix creates
it; the game doesn't ship one).

Remove other stutter fixes first: SCSKiller installs a `d3d12.dll` in the same folder
and also holds pipelines - two tools doing that at once isn't tested.

## Two options

The download has two settings files. Both build shaders ahead from the recipe file
(new in 0.5.0); they differ in what happens to a graphics pipeline that still isn't
ready when the game asks for it:

- **`glidepath.ini` - Option B (the default): stand-in pipelines.** It gets a stand-in
  at once and the real one compiles in the background; what it draws appears a few
  frames late the first time, instead of the frame stalling. Compute pipelines are never
  stood in for (skipping compute work can leave lasting glitches).
- **`Option A\glidepath.ini` - Option A: no stand-ins.** If you see anything wrong on
  screen (objects missing for more than a moment, flicker), copy this one over
  `glidepath.ini`. No pop-in; a pipeline that isn't ready is compiled while the game
  waits, as without the fix.

The 0.5.0 results above are with Option B.

## How it works

- **Building ahead from a recipe file** (new in 0.5.0): `glidepath_recipes.bin` lists
  the pipelines the game is known to ask for - their settings and the hashes of their
  shaders, none of the game's shader code. While the game loads, the fix finds those
  shaders in the game's own memory (including the copies Unreal keeps compressed until
  first use) and builds each pipeline in the background before the game asks for it.
  This is what makes the first session smooth.
- **Compute pipelines nobody recorded** (new in 0.5.0): in this game a compute pipeline
  is fully determined by its shader, so every compute shader that shows up in memory
  gets its pipeline built ahead, whether the recipe file lists it or not.
- **Shader preloading**: every shader pipeline the game builds is recorded in
  `glidepath_pipelines.bin` (beside the DLL, around 190 MB). At the next launch the
  recorded ones are built on 4 background threads, and when the game asks for one
  that already exists it gets it back at once. The file holds the game's own compiled
  shaders, so it is made on your PC by playing and never shared. Holding the
  pipelines costs about 1-1.5 GB of RAM.
- **GPU memory suballocation** (from Ishimura Patch): the game's small GPU memory
  requests are carved out of a few large blocks made ahead of time, instead of each
  one being a slow round trip to Windows and the driver. The blocks may take up to
  40% of the graphics memory Windows gives the game, and none is added once the card
  is at 90% of its budget.
- **Render targets in the pool** (new in 0.5.0): the game makes 80-90 render targets
  in one frame as an area loads, each waiting on Windows for its memory. They come from
  the pool's blocks too, and the fix initializes each one before the game uses it.
- **Engine settings at every launch**: the fix writes a few settings into the game's
  `Engine.ini` (in `LiesofP\Saved\Config\WindowsNoEditor`, beside the game) before the
  engine reads it: NVIDIA Aftermath crash tracking off, smoother level and texture
  streaming. Only settings this game has are written.
- The game's copy queue runs at high priority, so new areas' uploads finish sooner.
- Logs every hitch to `glidepath.log`, with what caused it, and saves a report if the
  GPU crashes.

Nothing in the game's files or code is modified. The fix hooks only Direct3D 12.

## Known limits

- **Game updates.** `glidepath_recipes.bin` was made with the game's
  `LOP-Win64-Shipping.exe` of 119,713,280 bytes. With another version of the game the
  file is not used (the log says so) until a new one is released; everything else keeps
  working, and pipelines are still recorded and preloaded from the second session.
- **Coverage.** The recipe file comes from the areas played while making it. Elsewhere,
  graphics pipelines fall to the stand-ins and compute pipelines are still built from
  the shaders found in memory.
- A few frames of 100-175 ms can remain while a new area loads (the game's own work as
  it makes ~1,000 GPU resources at once).
- While playing, a light background scan of the game's memory runs every few seconds.

## Settings

Everything is in `glidepath.ini`. **F9** switches the memory fix on and off while
playing (rising chime = on), **F8** marks a stutter in the log.
`[Shaders] Async = 0` turns the stand-ins off; `[Shaders] Preload = 0` turns the shader preloading off (recording carries on);
`[Shaders] Ahead = 0` turns building ahead off (`AheadCompute = 0` only the compute guessing);
`[Fix] SuballocateRenderTargets = 0` leaves render targets to the game.

## Building

`build.bat` (Visual Studio or Build Tools 2022, "Desktop development with C++").
Output: `dist\winmm.dll` (and the same file as `dist\version.dll`).

The recipe file is `profiles/glidepath_recipes.bin`, made from recordings with
`python tools/merge_recordings.py merged.bin <recordings...>` and
`python tools/make_recipes.py merged.bin glidepath_recipes.bin`. Recipe files with wider
coverage are welcome.

## Changes from Ishimura Patch

Marked `GLIDEPATH` in the source.

- Loads as `winmm.dll` or `version.dll` (`proxy.cpp`; export list generated by
  `tools/gen_proxy.py` from Windows' own DLLs) and passes their functions through.
- `ue5.cpp`: writes the game's `Engine.ini` at launch from `[UE.SystemSettings]`, as
  one block that is replaced whole each time; `[UE] ConfigFolder` may be relative to
  the game's folder (`..\..` here).
- `pso.cpp`: records the game's pipelines, preloads them at the next launch and hands
  back pipelines that already exist.
- Extra memory pools for zero-filled requests and an automatic pool cap (from the
  RESIDENT EVIL 4 version of this fix).
- `sampler.cpp`, `uecon.cpp`: a hitch recorder and an experimental console-variable
  setter, off in this profile.
- Dead Space / Frostbite-only parts left out: engine settings in memory
  (`frostbite.h`), the texture pool cap, the data read throttle, the development
  probe. Reflex is left to the game.
- This game's profile: `profiles/LiesOfP.ini`.
- 0.4.0: stand-in pipelines (`[Shaders] Async`, `pso.cpp`); frame timing that falls back to
  the kernel's present calls when something else takes over DXGI's Present; a controller
  recorder for automated test runs (`input.cpp`, off unless `[Input] Mode` is set); the last
  launch's log kept as `glidepath.last-launch.log`.
- 0.4.1: stand-in pipelines pass the private data mods attach to pipelines on to the
  real pipeline (a D3D12 wrapper mod, RE4RS, crashed the game with it kept on the
  stand-in), and turn themselves off when a `d3d12.dll` mod runs on Windows' own D3D12Core
  (`[Shaders] AsyncWithD3D12Mod = 1` forces them on); the recorded pipelines file is moved
  aside only by the game itself (another program that loads the DLL, such as a game's crash
  reporter, could move it while the game was still writing it).
- 0.4.1, also: the fix binds to the game's own device on the primary GPU (Unreal Engine makes a
  test device on every adapter first - an integrated GPU, or extra entries Windows lists for
  the same GPU, were picked up instead); a deadlock that left stand-ins compiling forever is
  fixed; only objects attached with `SetPrivateDataInterface` wait for the real pipeline.

- 0.5.0 (from the version of this fix for The First Berserker: Khazan):
  - `[Shaders] Ahead`: pipelines built ahead of the game from a recipe file
    (`tools/make_recipes.py`), with the shaders found by scanning the game's working set
    for DXBC containers - plain or LZ4-compressed the way Unreal Engine 4 keeps them -
    and checked by CRC or by the container's own checksum.
  - `[Shaders] AheadCompute`: compute pipelines built for compute shaders no recipe names
    (root signature chosen by the shader's constant-buffer count, a rule the recipe file
    carries).
  - `[Fix] SuballocateRenderTargets`: render targets and depth buffers placed in the pool
    and initialized (`DiscardResource`) at the front of the game's own queue.
  - Frame timing from the kernel's present calls when something else takes over DXGI's
    Present.

## Credits

- Ishimura Patch by lukeman3000 - the D3D12 suballocation, logging and crash report
  this is built on: https://github.com/lukeman3000/ishimura-patch
- MinHook by Tsuda Kageyu (`third_party/minhook`, its own license).
