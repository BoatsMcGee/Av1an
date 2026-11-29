# Input

Decoding, filtering and frame delivery. Everything downstream assumes frames are
available as Y4M, or as raw planes through a `FrameFeed`.

## Model

```rust
models::Input::Video { path, import_method: ImportMethod, filters: Vec<Ffms2Filter> }
models::Input::VapourSynth { path, import_method: VapourSynthImportMethod,
                             cache_path, filters: Vec<VapourSynthFilter> }
models::Input::VapourSynthScript { source, variables, index, filters,
                                   stream_concurrently }
```

| Variant | Decoder | Filter vocabulary |
|---|---|---|
| `Video` | native FFMS2 (`ffms2-sys`) | `Ffms2Filter` — only `OutputFormat` (resolution, bit depth, chroma) |
| `VapourSynth` | a VS source plugin (FFMS2, BestSource, DGDecNV, LSMASH) | any `VapourSynthFilter` |
| `VapourSynthScript` | the script's own source | `VapourSynthFilter`, chained onto the script's output node |

`VapourSynthScript.stream_concurrently` (default `true`) lets several encoders
pull frames from one script at once, bounding memory to a window; setting it to
`false` decodes a whole scene ahead instead.

## Runtime

`core::input::Input` mirrors the model and owns the decoder.

| Method | Purpose |
|---|---|
| `ensure_indexed(model, progress, &cancellation)` | validate → index → open; reports `Indexing`/`Opening` |
| `from_data` / `from_video` / `from_vapoursynth` | open without owning indexing |
| `as_data` | rebuild the model for saving |
| `clip_info` | cached `ClipInfo`: frames, fps, resolution, bit depth, colour |
| `frame_reader` | indexed reader; one filtered VS node per feed |
| `y4m_header` / `y4m_frame` / `y4m_frames` | serialise frames for encoders and filters |
| `frame_feed(first, end)` | raw planes borrowing backend memory, no `Frame` copies |
| `frame_sources(count)` | independent sources for parallel workers |
| `streams_concurrently` | whether parallel sources are cheap or contested |
| `as_vapoursynth_script` | re-open a native input through VS for filters it cannot run |

Progress is a callback (`OpenProgress`), not a channel: `ensure_indexed` is used
both by stages and by library callers, which may have their own reporting.

## Frame delivery

| Path | Allocation | Order | Used by |
|---|---|---|---|
| `FrameReader::y4m_frame(i)` | one buffer | any index | single passes, concat checks |
| `FrameReader::y4m_frames` | bounded window | in-order | encoders, FFmpeg filter |
| `FrameFeed` | no plane copies | strictly in order | TransNetV2 tiles |

`frame_feed::request_window()` sizes the VS request window. Windows keep only a
bounded number of frames resident, so memory is O(window) per worker, not O(clip).

## Filters

- `Ffms2Filter` is deliberately tiny: FFMS2 can only resize and convert, so a
  native input rejects (or converts) anything richer.
- `VapourSynthFilter` is the full model (`vapoursynth/vapoursynth_filters.rs`);
  each variant knows how to `invoke` itself onto a node.
- `Input::set_filters` adapts filters when the input kind changes;
  `unsupported_filters` reports what a native input had to drop.
- `has_time_altering_filters` marks trim/splice/select-every: those change frame
  counts, so a scene-detection input with them is not interchangeable with the
  main input.

## Files

| Path | Responsibility |
|---|---|
| `core/input/mod.rs` | enum, open/validate, frame readers/sources |
| `core/input/ffms2.rs` | indexing, plan, frame packing |
| `core/input/vapoursynth.rs` | source invocation, filter chaining, generated scripts |
| `core/input/frame_feed.rs` | raw plane feeds and request windows |
| `core/input/clip_info.rs` | clip description, colour metadata |
| `core/input/pixel_format.rs`, `color_range.rs` | format/range enums |
| `core/input/ffms2_filter.rs` | native filter model and VS conversion |
| `models/input.rs` | persisted input shapes, filter adoption |
