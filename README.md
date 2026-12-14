# RE4DLSS 2.1.0

REFramework plugin for **Resident Evil 4** (the 2023 remake, RE Engine, DirectX 12) that puts
**NVIDIA DLSS** or **AMD FSR 3.1 / FSR 4** in place of the game's FSR 2 upscaler, and adds
**DLSS or FSR frame generation** and **DLSS Ray Reconstruction** for the ray-traced
reflections. The game ships AMD FSR 2.1; with this add-on, FSR 2's quality
setting (or the add-on's render resolution, which adds Native: DLAA) picks the render size and the
chosen upscaler does the upscaling.

DLSS: NVIDIA RTX graphics card (frame generation: RTX 40/50). FSR 3.1: any DirectX 12 graphics
card; FSR 4: Radeon cards that support it (AMD's runtime picks). Needs **REFramework**, which comes with it (a nightly build: the stable
release v1.5.9.1 crashes with frame generation). **ReShade isn't needed any more** (2.0): RE4DLSS hooks the game's DirectX 12
calls itself. ReShade can stay installed for other add-ons such as RenoDX HDR, which still work
with it.

## What's new in 2.0

- **2.1.0**: **path tracing with Ray Reconstruction** (experimental): one checkbox switches on the
  engine's own path tracer, and DLSS Ray Reconstruction denoises it (thanks colardocookie and
  MiguelAlonso1). Also: the render resolution no longer flips back and forth when something else changes the game's upscaling quality (thanks colardocookie); Ray Reconstruction logs when and why it stops.
- **2.0.3**: works with REFramework's stable release v1.5.9.1 too, and REFramework now comes
  with RE4DLSS.
  - **REFramework included** (nightly build 01467, `dinput8.dll`): the stable release v1.5.9.1
    crashes the game as soon as frame generation starts (its own overlay keeps room for only
    three back buffers, frame generation's swapchain has six; fixed in REFramework's nightly
    builds). If an older REFramework is installed later, RE4DLSS keeps frame generation off and
    says why in its menu instead of crashing.
  - **RE4DLSS's settings show in REFramework's menu with the stable release**: they were only shown
    with REFramework's newer plugin API, though v1.5.9.1 has everything they need.
  - **Stuck on "waits for the game's FSR 2" with ReShade installed**: when REFramework loaded RE4DLSS at the
    same moment ReShade hooked DirectX 12, ReShade could overwrite RE4DLSS's hook and the game's
    graphics device went unseen. RE4DLSS now checks its hook before the game creates the device
    and hooks again on top of ReShade's.
- **2.0.2**: crash fixes, tested in every combination of ReShade on/off, DLSS / Ray
  Reconstruction / DLSS frame generation and FSR / FSR frame generation, with resolution changes.
  - **Crash right after starting without ReShade and with frame generation off** (any graphics
    card): RE4DLSS's hooks on the game's swapchain, REFramework's and Steam's overlay's called each
    other in a loop. The game's own swapchain is now left alone and REFramework hands RE4DLSS its
    frames.
  - **Crash creating Ray Reconstruction with ReShade and DLSS frame generation**: NVIDIA's runtime
    now always gets the same kind of DirectX 12 objects from DLSS as from frame generation.
  - **Crash changing the resolution with FSR frame generation**: it reused the previous
    frame's textures, which the resize had freed.
  - After a resolution change, the game's main view no longer keeps FSR 2 for about half a
    second (it was taken for a scope's view).
  - Crashes are logged in `RE4DLSS.log` with where they happened, also outside RE4DLSS, and
    `RE4DLSS-crash.dmp` is now written properly (it was empty before).
- **No ReShade needed.** RE4DLSS is now one REFramework plugin (`reframework\plugins\RE4DLSS.dll`)
  with its own DirectX 12 hooks (the same as RE2DLSS, RE3DLSS, RE7DLSS and VillageDLSS 2.0);
  everything it does is unchanged. With ReShade installed (for RenoDX HDR, for example), the two
  work together.
- **Settings in REFramework's menu** (Insert), saved in `RE4DLSS.ini`; 1.x's settings come over.
- The separate `RE4DLSS_Reflex.dll` plugin is gone (it's part of `RE4DLSS.dll`).

## What it does

- **DLSS or FSR 3/4 in place of FSR 2** (F9 to switch on and off): DLSS Super Resolution
  310.9.16, or AMD FSR (SDK 2.4.0: FSR 4 where the GPU supports it, FSR 3.1 elsewhere), takes over
  FSR 2's upscaling pass, with the inputs the game prepares for FSR 2 (colour, depth, motion
  vectors, jitter; FSR also gets the game's reactive mask and camera). History resets follow
  FSR 2's.
- **Upscaler**: Auto (default: DLSS on RTX cards, FSR otherwise), DLSS, or FSR 3.1 / FSR 4.
- **Frame generation**: Off (default), DLSS 2x / 3x / 4x / Dynamic (NVIDIA Streamline 2.14.16,
  RTX 40/50; 3x and 4x need an RTX 50; with NVIDIA Reflex), or FSR 2x (any DirectX 12 card). It
  uses the game's depth, motion vectors and camera, and works with any of the upscalers, including
  the game's own FSR 2. Switching it on, or between DLSS and FSR, takes a game restart.
- **Lower latency with DLSS frame generation** (1.4.6): Reflex's wait now happens right before
  the game reads input (keyboard and mouse, controllers), through REFramework (since 2.0 inside
  RE4DLSS.dll), instead of after the game had already read the frame's input. In testing it
  cut the time from input to the finished frame by about 14 ms (38 -> 24 ms, frame generation 2x)
  at the same frame rate. **NVIDIA Reflex**: On, or On + Boost (keeps the GPU's clocks up).
- **Render resolution**: Native (100%: DLAA, or FSR's native anti-aliasing), which the game's menu
  doesn't offer, or Quality (67%), Balanced (59%), Performance (50%) or Ultra Performance (33%).
  It sets the game's FSR 2 quality while upscaling is on (and keeps it there); "Game's FSR 2
  setting" leaves it to the menu. This needs REFramework: the bundled script
  `reframework\autorun\RE4DLSS.lua` sets it.
- **Sharpening**: FSR 2's sharpening pass still runs on the upscaled image, so the game's
  Sharpness setting applies as before.
- **DLSS model**: Automatic (default: K, M at Performance, L at Ultra Performance, as NVIDIA recommends), or K, J, L or M (DLSS 4.5) at every resolution, or NVIDIA's default.
- **Game exposure** (on by default, Advanced tab): DLSS and FSR 3.1 get the exposure the game's FSR 2 computes instead of
  estimating it themselves: steadier brightness and less ghosting when the lighting changes. FSR 4 measures its own
  (1.4.0 gave it the game's too, which crashed the game for a Radeon user).
- **Effect mask** (on by default, Advanced tab): the mask the game makes for its FSR 2 (particles, transparent effects) now goes to DLSS as well as FSR 3.1,
  which then trust the current frame more there: less ghosting and smearing on effects.
- **Full-resolution reflections** (off by default, Settings tab): the bundled REFramework script
  makes the game ray trace its reflections at the full render resolution instead of a reduced one:
  sharper reflections, especially with Ray Reconstruction, at a GPU cost.
- **Ray Reconstruction** (DLSS only, off by default): with the game's ray tracing on,
  NVIDIA's DLSS Ray Reconstruction 310.9.16 replaces DLSS Super Resolution. It upscales and cleans up
  the noise in the ray-traced reflections, with guides built from the game's G-buffer and camera.
  **Ray Reconstruction model**: NVIDIA's default, D, E or F; an override in the NVIDIA App takes
  precedence. By default (Auto, 1.4.4) the add-on looks at how finely the game ray traces: at the
  render resolution (as with a Graphics Enhancement script's higher ray tracing quality) the game's
  frame-to-frame denoising is skipped and Ray Reconstruction does it; at the game's own, smaller
  size the rays are too sparse for that, so the game's denoiser stays and Ray Reconstruction cleans
  up after it. The Advanced tab can choose either always, or skip all of the game's denoiser.
  Advanced also shows the surface pictures Ray
  Reconstruction gets (colour, reflectivity, normals, roughness). Without ray tracing (menus, some
  cutscenes, or ray tracing off) it uses Super Resolution. Also works when a mod turns on the
  game's hidden ray-traced global illumination (such as the RE4R Graphics Enhancement REFramework
  script): Ray Reconstruction then gets the GI as well as the reflections.
  With path tracing on (below), Ray Reconstruction denoises the path tracer instead.
- **Path tracing (experimental)** (off by default, Settings tab): the engine's own built-in path
  tracer (`via.render.ExperimentalRayTrace`, the one REFramework's Ray Tracing Tweaks can turn on)
  replaces the game's lighting: lighting, shadows and reflections all path traced. The bundled
  `RE4DLSS.lua` switches it and holds it every frame, so leave REFramework's own Ray Tracing Tweaks
  off, and keep the game's Ray Tracing option on. Nothing in the game denoises it, so with DLSS, Ray
  Reconstruction is switched on with it and does. **Path tracing quality**: Fast (1 bounce, 1 sample
  per pixel), Balanced (2, 1), High (2, 2, default) or Ultra (3, 2). Very demanding; with FSR it
  stays noisy. Ini keys: `Lighting` (2 path tracing, -1 the game's own), `PathTracingQuality` (0-3).
  In RE4, switch path tracing on here rather than with REFramework's Ray Tracing Tweaks: Ray
  Reconstruction only follows the path tracer while this setting is on. Ray Reconstruction for
  it by colardocookie (PR #1).

Settings are in REFramework's menu (Insert key) under **RE4DLSS**: what's running at the top, then
Settings, Status and Advanced tabs. They're saved in `RE4DLSS.ini` next to `re4.exe` (2.0 copies
1.x's settings from `ReShade.ini`'s `[RE4DLSS]` section the first time).

## Install

**Updating from 1.x**: uninstall RE4DLSS 1.x first (in Fluffy Mod Manager, or delete
`RE4DLSS.addon64` and `reframework\plugins\RE4DLSS_Reflex.dll`). While `RE4DLSS.addon64` is still
there, 2.0 stays off and says so in its menu section, so the two never run together.

**With Fluffy Mod Manager**: put `RE4DLSS-2.1.0.zip` in Fluffy Mod Manager's `Games\RE4R\Mods`
folder (or drag it onto the manager) and enable it. It installs into the game folder:

- `reframework\plugins\RE4DLSS.dll` (the plugin: everything RE4DLSS does, including Reflex's
  lower-latency timing)
- `dinput8.dll` (REFramework, nightly build 01467: see step 1 below)
- `nvngx_dlss.dll` and `nvngx_dlssd.dll` (NVIDIA's DLSS and Ray Reconstruction runtimes, 310.9.16)
- `streamline\` (NVIDIA's frame generation runtime, Streamline 2.14.16, with copies of
  `nvngx_dlss.dll` and `nvngx_dlssd.dll`)
- `amd_fidelityfx_loader_dx12.dll`, `amd_fidelityfx_upscaler_dx12.dll` and
  `amd_fidelityfx_framegeneration_dx12.dll` (AMD's FSR runtime, SDK 2.4.0)
- `reframework\autorun\RE4DLSS.lua` (sets the render size for the render resolution dropdown)
- `RE4DLSS-README.md`, `RE4DLSS-THIRD_PARTY_NOTICES.txt`, `RE4DLSS-licenses\`

**By hand**: copy the contents of the zip's `RE4DLSS` folder into the game folder (where
`re4.exe` is), leaving out `modinfo.ini`.

Then:

1. REFramework comes with RE4DLSS (`dinput8.dll` next to `re4.exe`, nightly build 01467; it
   replaces a REFramework already installed there). RE4DLSS loads as its plugin. Any REFramework with
   plugin API 1.10 or later runs RE4DLSS, but frame generation needs one built on 2025-03-08 or
   later: the stable release v1.5.9.1 keeps room for only three back buffers while frame
   generation's swapchain has six, so its own overlay crashes the game ("Fatal D3D error (7)").
   With such a REFramework RE4DLSS keeps frame generation off and says why in its menu.
2. In the game's graphics settings, turn **FidelityFX Super Resolution 2** on. With FSR 2 off
   (TAA), the add-on does nothing.
3. Upscaling is on by default (DLSS on RTX cards, FSR otherwise); REFramework's menu (Insert),
   RE4DLSS picks the upscaler, render resolution and frame generation and shows what's running.

If the NVIDIA App has a DLSS model override for the game, it takes precedence over the model here.

## Notes

- Tested at 3840x2160 on an NVIDIA RTX card at every FSR 2 quality, and with DLSS frame
  generation 2x; Ray Reconstruction at Quality and Ultra Performance with ray tracing on, and with
  the RE4R Graphics Enhancement and RE4R RELighting scripts (ray-traced GI, AO and shadows on).
- 2.0 tested at 3840x2160 on an NVIDIA RTX card with ReShade, RenoDX HDR and GITC Uplift installed:
  DLSS and Ray Reconstruction (Quality, Performance), DLSS frame generation 2x, Reflex at input, the
  biosensor scope (keeps FSR 2), the settings in REFramework's menu. 2.0.2 also tested (NVIDIA card) in every combination of ReShade on/off with DLSS, DLSS
  frame generation, FSR and FSR frame generation, with resolution changes.
- 2.0 is new code under the hood (its own DirectX 12 hooks in place of ReShade's): if something
  that worked in 1.4.6 doesn't, `RE4DLSS.log` next to `re4.exe` is the place to look, and 1.4.6
  can still be installed instead.
- Works with REFramework: REFramework hooks NVIDIA's frame generation DLL in a way that would hang
  the game at launch; the add-on steps around that hook while the game's swapchain is created.
- Frame generation gets the picture without the HUD, so the HUD doesn't warp.
- Biosensor scope (1.4.5): the scope's picture is a second, small view the game upscales with
  FSR 2; it keeps the game's FSR 2 while the main view gets DLSS or FSR 3/4. (Before 1.4.5 the
  add-on rebuilt DLSS for both views every frame while aiming it: slowdown, then a
  DXGI_ERROR_DEVICE_HUNG crash with Ray Reconstruction.) Frames where the game draws no new
  main view while aiming it no longer switch frame generation off and on. 1.4.6: any scope's
  picture keeps FSR 2, whatever its size (only the game's largest view gets DLSS or FSR 3/4).
- With upscaling off (F9) or the dropdown on "Game's FSR 2 setting", the script puts the game's
  FSR 2 quality back.
- FSR 3.1/4 through this add-on is untested on Radeon cards so far.
- `RE4DLSS.log` next to `re4.exe` records what the add-on did and why it fell back to FSR 2, if
  it did; `streamline\sl.log` is NVIDIA's frame generation log.

## Building

`build.ps1` builds `bin\RE4DLSS.dll` (the REFramework plugin) with Visual Studio 2022's C++ tools
(MSVC): `-Install` copies it, the NVIDIA and AMD runtimes and the REFramework script into the game
folder (switching off a 1.x install there); `-Package` makes the Fluffy Mod
Manager zip in `bin\release`. The runtimes aren't in the repository: put NVIDIA's signed
`nvngx_dlss.dll` and `nvngx_dlssd.dll` 310.9.16 in `third_party\bin`, the Streamline 2.14.16 release's `bin\x64` in
`third_party\streamline\bin\x64`, and AMD's signed FSR SDK 2.4.0 DLLs
(`Kits\FidelityFX\signedbin`) in `third_party\fidelityfx\bin`. `src\rdx` is the DirectX 12 hook
layer that serves ReShade's add-on API in place of ReShade (RE2DLSS's `probe\FINDINGS.md`: why a
REFramework plugin can do this). `docs\FINDINGS.md` describes the
game's FSR 2 passes, `docs\FSR.md` the FSR upscaler and `docs\FRAMEGEN.md` frame generation.

## Licence

MIT (see `LICENSE`). Third-party code and NVIDIA's and AMD's runtimes: `THIRD_PARTY_NOTICES.txt`.
