---
name: audio-optimization
description: "Audio import for memory/size: load type, compression, quality, sample rate, mono, overrides."
requires:
  unity: ">=6000.0"
tools: [import, diagnostics]
---

# Audio optimization

## When this applies

Audio uses too much memory or build size, a scene loads slowly, playback stutters on a device, or the user asks to
"optimize audio". Every clip's import settings decide how it is stored on disk and in memory.

## The settings and what they cost

**Load Type** (`loadType`), per platform:

| Value | Memory | Use for |
|---|---|---|
| `DecompressOnLoad` | decoded to PCM when loaded: about 10x the Vorbis size, about 3.5x for ADPCM | short sounds played often (no decode cost when playing) |
| `CompressedInMemory` | stays compressed, decoded while playing on the mixer thread | longer effects and voice that would be large decompressed |
| `Streaming` | a small buffer read from disk while playing; about 200 KB overhead per clip even unloaded | music and long ambience |

**Compression Format** (`compressionFormat`): `PCM` (uncompressed, no CPU cost, large; very short effects),
`ADPCM` (a fixed 3.5:1, cheap to decode; noisy effects played in numbers, such as footsteps, impacts, weapons; poor
for music), `Vorbis` (smallest, tunable with `quality`; music, dialog, medium effects). Platform overrides can also
use platform formats (`MP3` and console formats); the default settings take only `PCM`, `Vorbis` and `ADPCM`, which
every platform decodes.

Other keys:
- `quality`: 0 to 1 here (the Inspector shows a percentage). Applies to Vorbis/MP3 only. Unity's advice: lower it
  until the loss is audible, then raise it slightly.
- `sampleRateSetting`: `PreserveSampleRate` (default), `OptimizeSampleRate` (from the highest frequency present), or
  `OverrideSampleRate` with `sampleRateOverride` (8000, 11025, 22050, 44100, 48000, 96000 or 192000). The Manual
  describes the reduction for PCM and ADPCM.
- `forceToMono`: halves a stereo clip. Right for most sound effects, especially 3D-positioned ones; keep stereo for
  music and deliberate stereo ambience.
- `preloadAudioData` (per platform): load the clip's data when the scene loads. Off means a script calls
  `AudioClip.LoadAudioData` before playing, or the first play can stall on a large clip.
- `loadInBackground`: load without blocking the main thread; a play request waits until the clip is loaded.

**Rules of thumb:** UI clicks and short one-shots: Decompress On Load, ADPCM (or PCM if tiny), mono. Medium effects
and voice: Compressed In Memory, Vorbis. Music: Streaming, Vorbis, Preload off.

## Steps

1. **Find the problems:** `run_project_audit` with `categories:["audio"]` (optionally `folders`). It checks, for the
   active build target's effective settings (its platform override when it has one):
   - Decompress On Load on clips of 10 s or more (high severity from 60 s), with the PCM size estimate;
   - stereo clips under 5 s with Force To Mono off;
   - clips of 60 s or more with Preload Audio Data on and not streamed;
   - PCM on clips when the active target is Android or iOS.
   Each issue's `fix_hint` is a ready `set_import_settings` call.
2. **Read a clip:** `get_import_settings` with `path` set to one clip (it refuses folders). `settings` are the
   defaults; `platforms` lists each installed platform's effective values and whether it is `overridden`.
3. **Change defaults:** `set_import_settings` with `paths` (a list of clips), or `folder` plus `filter:"t:AudioClip"`
   (subfolders included, at most 200 assets), and `settings`, for example
   `{"loadType": "Streaming", "compressionFormat": "Vorbis", "quality": 0.6, "preloadAudioData": false}`.
   On the analysis turn the call is a preview (current and proposed values per clip); it applies in a plan step.
4. **Per platform:** `platform_overrides` `{"Android": {"compressionFormat": "Vorbis", "quality": 0.4}}`.
   `{"Android": {"overridden": false}}` removes the override. A change to the defaults doesn't reach a platform that
   has an override, so check `platforms` first. WebGL takes no audio override (the tool refuses it): Unity encodes Web
   audio as AAC and the browser can't stream, so set the defaults instead.
5. The tool reimports by default (`reimport:false` only saves the `.meta` files). Ctrl+Z can't undo it; the result
   lists the old values, which restore it in another call.

## Verify

- Run the audit again: the fixed issues are gone.
- `get_performance_stats` (snapshot works in Edit mode; in Play mode it covers the running scene) for
  `memory.system_used_mb` before and after. It has no audio-only counter; the Profiler's Audio module shows audio
  memory and DSP CPU per clip, which the user can open.
- The clip's Inspector shows the imported size and ratio for the selected platform.

## Pitfalls

- **Decompress On Load on music** is the most common memory trap: a 3-minute stereo track is about 30 MB as PCM.
- **Compressed In Memory in Chromium browsers** falls back to Decompress On Load (a Chromium bug, per the Manual).
- **Streaming everything:** each streamed clip has its own buffer and disk reads; short effects should not stream.
- **ADPCM on music** adds audible artefacts; Vorbis at a lower quality usually sounds better at a smaller size.
- **Force To Mono** down-mixes and then peak-normalizes, so its level changes; recheck the AudioSource volume.
- **Seamless loops in Web builds:** the AAC encoder can shift the first 1024 samples; the Manual suggests WAV sources.
- A folder call takes only clips whose importer accepts every key you send; `skipped` counts the others by importer.

## Docs

The Manual links are the 6000.3 pages; for 6000.0, change `6000.3` to `6000.0` in the URL. `unity_docs` (the `docs` family) reads them.

- [Audio Clip Import Settings reference](https://docs.unity.com/en-us/engine/6000.3/manual/audio/reference/class-audio-clip.md)
- [Audio file compression in Unity](https://docs.unity.com/en-us/engine/6000.3/manual/audio/files/compression.md)
- [Audio in Web](https://docs.unity.com/en-us/engine/6000.3/manual/platform-specific/webgl/develop/audio.md)
- [Audio](https://docs.unity.com/en-us/engine/6000.3/manual/audio.md)
- [AudioImporterSampleSettings](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityeditor/audioimportersamplesettings.md)
