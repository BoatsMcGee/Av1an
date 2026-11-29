# Scene Concatenator

Joins the scene artifacts into the final file. Also the stage that admits the
destination: it verifies every artifact, muxes into a staging directory, then
publishes atomically.

## Inputs

- `{scenes_directory}/{scene_id}.{ext}` for every scene, in index order.
- Optional original input path (for copied tracks, chapters, attachments).
- `SceneConcatenatorConfig { method, scenes_directory, output }`;
  `effective_output()` is the mux destination, falling back to `Condor::output`.

## Methods

| `ConcatMethod` | How | Video requirement |
|---|---|---|
| `MKVMerge(MkvmergeConfig)` | `mkvmerge` with track/chapter/metadata/attachment mapping | Matroska-compatible codec |
| `FFmpeg(FfmpegConfig)` | `ffmpeg` concat with track maps, extra inputs, filters | anything FFmpeg reads |
| `Ivf` | byte-level concatenation of IVF parts | IVF (AV1/VP8/VP9) |

IVF rules: version-0 32-byte headers, matching codec and dimensions, equal
rational timebases, nondecreasing timestamps, checked `u64` timestamp
arithmetic, and each part's origin removed once. The first input's exact
rate/scale is preserved; the record count must fit `u32`.

## Flow

```
admit_final(destination, sources, overwrite)
  ├─ every scene artifact: identity + non-empty + declared frame count
  ├─ validate_scene_paths: file, non-empty, readable
  └─ staging dir `.condor-output-*` beside the destination
mux (mkvmerge | ffmpeg | ivf) ──▶ staged file
publish: persist_output(staged, destination, overwrite)
```

- Muxing happens in a private sibling temp directory: some muxers refuse to
  overwrite, and a same-directory rename keeps the publish atomic.
- `persist_output` uses `persist` (overwrite consent) or `persist_noclobber`, so
  a file that appeared after admission is never replaced silently.
- Progress is parsed from the muxer's own output; a non-zero exit fails the
  stage even if a file exists.

## Invariants

- The destination must not alias any declared source, must not be a symlink, and
  must not already exist without `output.overwrite`.
- On force, the staged output is deleted; the previous destination is untouched.
- Scenes are validated before the muxer starts, so a missing scene fails before
  writing anything.

## Files

| Path | Responsibility |
|---|---|
| `core/sequence/scene_concatenator/mod.rs` | admission, dispatch, publication |
| `core/sequence/scene_concatenator/mkvmerge.rs` | mkvmerge argv, track maps |
| `core/sequence/scene_concatenator/ffmpeg.rs` | ffmpeg concat, extra inputs |
| `core/sequence/scene_concatenator/ivf.rs` | IVF header/timebase validation and splice |
| `core/sequence/scene_concatenator/source.rs` | extra mux source admission |
| `models/sequence/scene_concatenator/` | method, track, chapter, metadata models |
| `core/output.rs` | `admit_output`, `persist_output`, path resolution |
