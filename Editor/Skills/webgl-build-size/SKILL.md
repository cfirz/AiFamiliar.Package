---
name: webgl-build-size
description: "Smaller Web (WebGL) builds: compression, stripping, exceptions, texture formats, size reports."
requires:
  unity: ">=6000.0"
tools: [settings, build, import, diagnostics]
---

# WebGL build size

## When this applies

A Web (WebGL) build downloads slowly, is too big for a host (Unity Play takes builds under 1 GB; mobile browsers
limit WebAssembly size), or the user asks to shrink it. Size comes from three places: the code (`.wasm` and the
framework `.js`), the data (`.data`: scenes, textures, audio, meshes, fonts), and how both are compressed for download.

## Settings, and who sets them

All Player keys below go through `set_project_settings` with `section:"player"` and `target:"WebGL"` (the `webgl.*`
keys refuse other targets). Read them first with `get_project_settings` `section:"player"` `target:"WebGL"`.

| Setting (Inspector) | Key and values | Recommendation |
|---|---|---|
| Publishing Settings > Compression Format | `webgl.compressionFormat`: `brotli`, `gzip`, `disabled` | `brotli` (smallest; Chrome and Firefox decode it natively only over HTTPS); `gzip` if the host can't serve Brotli |
| Publishing Settings > Decompression Fallback | `webgl.decompressionFallback`: true/false | off when the server sends `Content-Encoding`; on adds a JavaScript decompressor (bigger loader, slower start, no streaming WebAssembly compile) |
| Publishing Settings > Enable Exceptions | `webgl.exceptionSupport`: `none`, `explicitly_thrown_exceptions_only`, `full_without_stacktrace`, `full_with_stacktrace` | `none` for release (smallest, fastest; any exception stops the content); more while testing |
| Publishing Settings > Data Caching | `webgl.dataCaching`: true/false | on: the `.data` file is cached in IndexedDB for later visits |
| Other Settings > Strip Engine Code | `stripEngineCode` (global) | on |
| Other Settings > Managed Stripping Level | `managedStrippingLevel`: `disabled`, `minimal`, `low`, `medium`, `high` | `high`, with a `link.xml` for anything used only through reflection |
| Other Settings > API Compatibility Level | `apiCompatibilityLevel`: `net_standard`, `net_framework` | `net_standard` (smaller) |

No key covers these, and `set_project_settings` refuses `raw_fields` for the player section, so only the user can
set them, in the Editor:
- **IL2CPP Code Generation** (Other Settings): "Optimize for code size and build time" is Unity's Web recommendation.
- **Debug Symbols** off, and **Target WebAssembly 2023** on where the Publishing Settings offer it (it gives
  exceptions without the overhead of Enable Exceptions).
- **Code Optimization** in the Web Build Profile: Disk Size (or Disk Size with LTO for shipping builds) favors a
  small `.wasm`; the default is Shorter Build Time.
- **Texture Compression** in the Web Build Profile or Player settings (the Build Profile wins; it is stored in
  `Library/`, not version control): DXT for desktop browsers, ASTC or ETC2 for mobile browsers. A device without the
  format decodes in software, which costs memory and speed.

## Steps

1. **Target.** `get_build_settings`: the active target must be WebGL for `build_player` and for the audit's Web
   check. If it isn't, `manage_build_settings` `action:"switch_target"` with `target:"webgl"` (it runs after the turn
   or step and reloads scripts; refused while a Build Profile is active, so first `manage_build_settings`
   `action:"set_active_profile"` with `profile:"platform"`). Both run in a plan step; the analysis turn only previews
   them. The Web Build Support module must already be installed.
2. **Audit.** `run_project_audit` with `categories:["textures", "audio", "meshes", "build_settings",
   "project_settings"]` and `severity_min:"info"`. With WebGL active it flags compression Disabled; the
   development-flags check (info severity, hidden by the default `low`) flags a Development Build, which is never
   shipped: it isn't compressed or minified.
3. **Player keys.** One `set_project_settings` call, for example `settings` `{"webgl.compressionFormat": "brotli",
   "webgl.exceptionSupport": "none", "webgl.dataCaching": true, "stripEngineCode": true, "managedStrippingLevel":
   "high"}`. On the analysis turn it only previews; it applies in a plan step. A change to the API level reloads
   scripts after the step, so put that call last. Unity writes `ProjectSettings/` at the next File > Save Project
   or when the Editor quits; an active Build Profile that overrides Player settings is saved at once.
4. **Assets.** Textures are usually the largest data: `set_import_settings` with `platform_overrides`
   `{"WebGL": {"maxTextureSize": 1024, "format": "ASTC_6x6"}}` for mobile-first builds, or `{"WebGL":
   {"crunchedCompression": true}}` (the Web size page recommends Crunch for compressed textures), applied in a plan
   step. Audio takes no
   WebGL override (Web audio is AAC); shrink it with the default settings (`audio-optimization`). Remove unused
   packages and assets in `Resources/`, which always ship.
5. **Build and measure.** `build_player` (in an approved plan step; it takes minutes) with `development:false`. The
   result has `totalSizeBytes` and `largestFiles` (the 20 largest output files with `role` and `sizeBytes`).
   `largestAssets` is empty on 6000.3 player builds, so for a per-asset list the user opens the Editor log after the
   build (the Console window's More menu > Open Editor Log), which lists assets by size.
   `get_build_settings` `lastBuild` repeats the last build's summary.
6. Change one group at a time and rebuild, so each saving is measured.

## Verify

- Compare `totalSizeBytes` and the `.wasm` and `.data` rows of `largestFiles` before and after.
- Serve the build over HTTPS with `Content-Encoding: br` (or `gzip`) on the compressed files; without it (and with
  the fallback off) the browser can't load them. The Manual has Apache, Nginx, IIS and Node.js samples.
- Test in a browser: a stripping error shows in the JavaScript console as "Could not produce class with ID",
  which a `link.xml` entry for that class fixes.

## Pitfalls

- **Brotli over plain HTTP** fails in Chrome and Firefox; use HTTPS or gzip.
- **High stripping breaks reflection** (serializers, DI, AssetBundles with classes not in the main build): preserve
  those types in `link.xml`.
- **Exceptions `none`** turns any thrown exception into a stopped app; keep them on in test builds.
- **The Web Build Profile's Texture Compression** overrides the Player setting and isn't in version control, so
  two machines can build different sizes.
- **Development builds** are uncompressed and much larger; check the build settings flags before measuring.

## Docs

The Manual links are the 6000.3 pages; for 6000.0, change `6000.3` to `6000.0` in the URL. `unity_docs` (the `docs` family) reads them.

- [Distribution size and code stripping](https://docs.unity.com/en-us/engine/6000.3/manual/platform-specific/webgl/building-distribution/distributionsize-codestripping.md)
- [Recommended Player settings for Web](https://docs.unity.com/en-us/engine/6000.3/manual/platform-specific/webgl/building-distribution/web-optimization/player.md)
- [Remove unused resources from your Web build](https://docs.unity.com/en-us/engine/6000.3/manual/platform-specific/webgl/building-distribution/web-optimization/remove-resources.md)
- [Web build settings reference](https://docs.unity.com/en-us/engine/6000.3/manual/platform-specific/webgl/building-distribution/web-build-settings.md)
- [Web Player settings](https://docs.unity.com/en-us/engine/6000.3/manual/platform-specific/webgl/develop/class-player-settings-web-gl.md)
- [Texture compression in Web](https://docs.unity.com/en-us/engine/6000.3/manual/platform-specific/webgl/develop/texture-compression.md)
- [Deploy a Web application](https://docs.unity.com/en-us/engine/6000.3/manual/platform-specific/webgl/building-distribution/deploying.md)
- [Cache behavior in Web](https://docs.unity.com/en-us/engine/6000.3/manual/platform-specific/webgl/develop/caching.md)
- [Reducing the file size of the build](https://docs.unity.com/en-us/engine/6000.3/manual/building-and-publishing/reducing-filesize.md)
