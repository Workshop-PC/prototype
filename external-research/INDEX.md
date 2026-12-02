# prototype: what others have published

One line per lead: what it is, where it is (a link), when it was checked, and its status
(`new` / `tried, worked` / `tried, did not work` / `not for us`). Only /gr edits this file.

Last swept: 2026-12-02 (CHECK-IN, by /gr in /lanes:fullscan); first FULL pass 2026-11-21. The project name does not say which game, so both Prototype (2009) and Prototype 2 (2012) are covered. PCGamingWiki was read through its API (page text opened); Nexus could not be opened (403). Every web line is `[reported]`: it is what a published page says, not something we measured.

## Prototype (2009)
- PCGamingWiki: Titanium engine, D3D9, 32-bit exe only; retail SecuROM, Steam version no DRM listed; 500 FPS cap but the game updates at 66.666 FPS internally (frame doubling, mouse breaks above 60, vehicle hijacks fail above 144); FOV only by hex-editing prototypeenginef.dll, offsets changed by the 2025 patch; no VR or stereo listed - https://www.pcgamingwiki.com/wiki/Prototype - checked 2026-11-21 - new - [reported]
- PrototypeFix (ASI + ini): FPS / tick-rate unlock, custom resolution, DirectInput fix; reportedly broken by the 29 Sep 2025 Steam update; no public source found - https://www.nexusmods.com/prototype/mods/52 - checked 2026-11-21 - new - [reported]
- RCF archives unpack with a Scarface RCF extractor (from a mod's install guide) - https://www.nexusmods.com/prototype/mods/103?tab=docs - checked 2026-11-21 - new - [reported]
- HelixMod 3D Vision fix by Chiz (2012-03-01): HUD and crosshair to depth only - https://helixmod.blogspot.com/2012/03/prototype.html - checked 2026-11-21 - new - [reported]

## Prototype 2 (2012)
- PCGamingWiki: Titanium 2.0, D3D 9.0c, 32-bit; internal 60 FPS lock with duplicated frames; mouse acceleration tied to frame rate; FOV hackable; VR not covered - https://www.pcgamingwiki.com/wiki/Prototype_2 - checked 2026-11-21 - new - [reported]
- Prototype2Fix: FOV offset, loose files override the RCF archives, tick-rate removal; not fully updated for the 2025 patch - https://www.nexusmods.com/prototype2/mods/42 - checked 2026-11-21 - new - [reported]
- FOV fix (ultrawide) - https://community.pcgamingwiki.com/files/file/1542-prototype-2-fov-fix/ - checked 2026-11-21 - new - [reported]
- Command-line arguments and a debug menu, by Gibbed - https://blog.gib.me/2012/07/24/prototype-2-command-line-arguments/ and https://blog.gib.me/2012/08/01/prototype-2-debug-menu-v1/ - checked 2026-11-21 - new - [reported]
- HelixMod 3D Vision fix by HeliX (2013-02-20): shadows, lights, reflections, HUD fixed; users report 15-25 FPS in 3D (CPU-bound) - https://helixmod.blogspot.com/2013/02/prototype-2-3d-vision-fix.html - checked 2026-11-21 - new - [reported]

## Searched, nothing found (2026-11-21)
VorpX (neither game on the supported list, https://www.vorpx.com/supported-games/), Luke Ross R.E.A.L., Flat2VR listing, Cheat Engine or free-camera tables, Geo-3D / 3Dmigoto, PrototypeFix source on GitHub. UEVR does not apply.

## Best first step [hypothesis]
Prototype 2 is the more workable: better fix tooling and a fuller stereo fix. Both are D3D9 32-bit, so a VR mod means wrapping D3D9 (e.g. dgVoodoo or DXVK to D3D11, then a stereo injector). Use the Helix shader fix as the map of what breaks in stereo and Prototype2Fix's FOV / tick-rate work as the camera hook. First check whether the post-2025 exe still takes these fixes.

## Check-in 2026-11-29
- nothing new since 2026-11-21 for either game (checked: PCGamingWiki revision history through its API, last edit 2026-10-31; the VorpX supported-games list; web search for a Prototype VR mod, 3Dmigoto, free camera or a PrototypeFix update; GitHub search) - checked 2026-11-29 - [reported]
- Cross-project: a third-party VR mod for another 32-bit D3D9 game (Psychonauts, 2005) uses a d3d9 proxy into a DXVK fork with an OpenXR session, the route this file's "Best first step" names; see the library inbox drop `2026-11-29-gr-dxvk-openxr-d3d9-vr-pattern.md` - checked 2026-11-29 - new - [reported]

## Check-in 2026-12-02
- Field guide for Prototype 2 on macOS (CrossOver/Wine, DXVK over MoltenVK), MIT, repo created 2026-07-25 (not found on earlier passes): the current 2025-09-29 Steam build runs without the old crash fixes; PrototypeFix/Prototype2Fix 1.8b still works on the 2025 exe with only its resolution features on (crash-fix patches off; the mod targets the 2012 exe); a missing `binkw32Hooked.dll` (ASI-loader chain) kills every launch; PE timestamps tell the builds apart (`prototype2.exe` 2012 = 1334251894, 2025 = 1756404256) - https://github.com/yigit353/prototype2-crossover-macos - checked 2026-12-02 - new - [reported]. It partly answers this file's "first check whether the post-2025 exe still takes these fixes" (resolution yes; FOV and tick-rate not stated) and shows the 2025 build drawing through DXVK - [hypothesis] for Windows
- nothing else new since 2026-11-29 (checked: PCGamingWiki revisions through its API, Prototype last edit 2026-10-31, Prototype 2 last edit 2026-06-27; web search for a Prototype / Prototype 2 VR mod; GitHub search for Prototype VR, PrototypeFix and Prototype2Fix) - checked 2026-12-02 - [reported]
- Not cited: a GitHub repo that ships only a modified `prototype2engine.dll` (a game file, no source, no licence) - checked 2026-12-02 - not for us
