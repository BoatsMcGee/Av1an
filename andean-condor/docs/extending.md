# Extending

Recipes for the four common changes. Each ends with the checks that will catch
the mistakes this crate cares about.

## Add a sequence

1. `models/sequence/x.rs`: `XConfig` + `XConfigHandler` (borrow accessor),
   `XData` + `XDataHandler` (mutable accessor), both `JsonSchema`.
2. Add the slots to `DefaultSequenceConfig` / `DefaultSequenceData` and implement
   the handler traits there.
3. `core/sequence/x.rs`: `DETAILS`, implement `Sequence` with the smallest
   handler bounds that work.
4. Validate cheaply; do indexing/caching/directory creation in `initialize`.
5. Report progress with the completion type matching the work.
6. Write results through `scene.sequence_data.get_x_mut()`.
7. If a later stage may resume from your output, save via the callback and add
   an admission check.
8. If your stage edits scene results, set the invalidation barrier
   (`ParallelEncoderData::invalidated`) or record reversible provenance.

Tests: pure model validation in `models/sequence/x/tests.rs`; sequence behaviour
in `core/sequence/x/tests/`.

## Add an encoder

1. `EncoderBase`: variant, `strum` serialization name, `default_passes`,
   `default_parameters`, `pass_parameters`, `output_extension`, `friendly_name`,
   `supports_photon_noise`.
2. `Encoder`: variant fields (always `executable`, `append_color_data`; include
   `pass`, `options`, `photon_noise`, `ffmpeg_filter` unless the tool cannot
   express them), then update every `match self` accessor.
3. `core/encoder/mod.rs`: one `parameters_with_output` arm (pass flags → colour
   data → user options → output flag) and any container/capability facts.
4. `color_data.rs`: how this encoder spells colour and HDR metadata; omit what
   it cannot express.
5. `capability::fixtures/probe.rs` if the encoder has capability probes.

Checks: `models/encoder/tests/settings.rs`, `core/encoder/capability/tests.rs`,
and the per-encoder scripts under `core/encoder/tests/` (`aom.rs`, `rav1e.rs`,
`svt_av1.rs`, `vpx.rs`, `avm.rs`).

## Add a filter

1. `VapourSynthFilter` variant with `Option` fields so unset means "unchanged".
2. Plugin wrapper under `vapoursynth/plugins/<plugin>/` implementing `Plugin`
   and `PluginFunction` (name, ID, required arguments).
3. Implement the variant's `invoke`, mapping errors into `VapourSynthError`.
4. If FFMS2 can express it, extend `Ffms2Filter::from_vapoursynth_filter`;
   otherwise leave it out so native inputs report it via
   `unsupported_filters`.
5. If it changes frame counts, make `has_time_altering_filters` aware of it.

## Add a metric

1. `QualityMetric` variant: `target_range`, `resolution`, engine-specific
   options; update `is_inverse_metric`, `is_cumulative`, `friendly_name`.
2. Native path: add the mapping in `metrics/vship.rs` and/or
   `metrics/fmetrics.rs`, reusing `probe::probe_selected_frames`.
3. Plugin path: wrapper implementing `MetricPluginFunction`, then register it in
   `plugin_available` and in `ResultProvenance::plugin_for_metric`.
4. Keep `metrics::engine()` the only place that decides order; never branch on
   availability at a call site.
5. Scores must carry `MetricBackend`; probe history and QC results are
   admitted against it.

## Conventions the code relies on

| Convention | Where it matters |
|---|---|
| Model validates, core opens | `validate` must stay cheap |
| Warnings are returned, not logged | `Vec<anyhow::Error>` from each phase |
| `Option<T>` in filters/config means "keep current" | filter adoption, config edits |
| Half-open frame ranges | every `Scene`, probe selection, concat |
| Zone-padded scene ids (`{:>05}`) | artifact paths and resume |
| Typed errors, no `unwrap` on user input | `unwrap_used` is a warning |
| Module `//!` header is the real design note | keep it accurate when behaviour changes |

## Verification

```
cargo check -p andean-condor
cargo test  -p andean-condor --lib
```

Process, cancellation and streaming changes also have isolated-process tests
(`core/encoder/tests/process_lifecycle.rs`,
`core/sequence/parallel_encoder/tests/`) that must keep passing; they exercise
kill/reap and publish-ordering seams that unit tests cannot.
