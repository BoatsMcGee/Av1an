# VapourSynth

Three layers: the persisted filter model, typed plugin wrappers, and generated
scripts for the cases that cannot be expressed by invoking a node.

## Filter model

`vapoursynth/vapoursynth_filters.rs` is the JSON face of every supported filter
(`VapourSynthFilter::Resize { … }`, `Trim { … }`, `WNNM { … }`, …). Each variant
knows how to apply itself to a node, so an input's `filters` list is just an
ordered chain.

`Ffms2Filter` conversion keeps native inputs honest: switching to FFMS2 keeps
only what FFMS2 can express; switching to VapourSynth converts the native resize
into a `Resize`.

## Plugin wrappers

```rust
trait Plugin            { const PLUGIN_NAME; const PLUGIN_ID; … }
trait PluginFunction    { const FUNCTION_NAME; const REQUIRED_ARGUMENTS; … }
trait MetricPluginFunction   // per-frame value collection for metrics
```

`plugins/mod.rs` resolves a plugin by ID, reads its registered argument
specification (`name:type[:opt];…`), sets arguments by type, invokes, and maps
every failure into `VapourSynthError` (not found, failed to load, function
missing, argument error, execution error).

Available wrappers:

| Module | Plugins |
|---|---|
| `bestsource`, `ffms2`, `lsmash`, `dgdecodenv` | source decoders |
| `standard` | `trim`, `splice`, `crop`, `add_borders`, `box_blur`, `reverse`, `select_every`, `assume_fps`, `plane_stats` |
| `resize` | bicubic, bilinear, lanczos, point, spline16/36/64, bob |
| `rescale` | rescale (native/HW) |
| `vship` | `ssimulacra2`, `butteraugli`, `cvvdp` |
| `vszip` | `ssimulacra2`, `xpsnr`, `wnnm`, `bilateral`, `box_blur`, `replace_frames` |
| `bm3d`, `mvutensils`, `zoomvtools` | denoise / motion analysis |
| `fgs` | `dav1d_fg` film-grain synthesis, format helpers |

## Script building

`script_builder/` emits a `.vpy` document for two cases:

- a `VapourSynthScript` input (user script + variables + track index), and
- `from_vapoursynth_scripted`, which bakes an input's filters into a script when
  a plugin function cannot be invoked directly from Rust.

The generated text is the escape hatch; prefer the typed wrappers, because they
keep errors typed and arguments validated.

## Environment

`get_api`, `get_environment`, `get_core` return `VapourSynthError` rather than
panicking. `get_clip_info` reads geometry from `VideoInfo` and colour metadata
from frame properties, translating VapourSynth conventions (0 = full range,
0-based chroma location) into the FFmpeg/H.273 numbering used everywhere else.

## Files

| Path | Responsibility |
|---|---|
| `vapoursynth/mod.rs` | API/core access, clip info, colour mapping |
| `vapoursynth/vapoursynth_filters.rs` | filter model and application |
| `vapoursynth/plugins/mod.rs` | plugin traits, lookup, argument marshalling |
| `vapoursynth/plugins/<name>/` | one wrapper per plugin |
| `vapoursynth/script_builder/` | `.vpy` generation |
| `core/input/vapoursynth.rs` | source invocation, filter chaining, scripted open |
