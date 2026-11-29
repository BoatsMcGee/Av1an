# Noise (Detector + Scaler)

Measures grain per scene, then scales Photon Noise ISO so the synthesised grain
matches the source. Two sequences because measurement and application are
independent: the detector writes numbers, the scaler edits encoder settings.

## Noise Detector

Builds a VapourSynth graph per scene with two branches — a lightly denoised
reference and a strongly denoised variant (default: WNNM with σ = 3 vs σ = 6,
both configurable) — and compares per-frame plane statistics.

```
input ─┬─ reference_filters ─┐
       └─ denoised_filters ──┴─ PlaneStats per frame ─▶ NoiseDetectorData
```

`NoiseDetectorData { noise, luminance, created_on }` is stored per scene. The
graph is chained onto the input's own filters, so detection sees the same frames
the encoder will. An interrupted detector keeps the scenes already measured.

Config: `NoiseDetectorConfig { input, reference_filters, denoised_filters }`.

## Noise Scaler

Maps a scene's measured noise onto a Photon Noise ISO multiplier:

```
scaler = clamp(noise / threshold, minimum_scaler, maximum_scaler)
```

- Applies to scenes whose encoder can carry grain: AOM, RAV1E, and SVT-AV1
  without an explicit `film-grain` option.
- `scale_chroma` also scales the chroma ISO.
- Stores `NoiseScalerData { scaler, baseline }`, where
  `NoiseScalerBaseline { original, scaled, context }` keeps the exact
  `PhotonNoise` before and after plus a dependency snapshot, so a later edit can
  be undone exactly (rounded ISO values cannot be inverted).
- `restore()` refuses if the encoder's Photon Noise changed since scaling —
  that is a user edit, not a stale record.

Config: `NoiseScalerConfig { threshold, minimum_scaler, maximum_scaler, scale_chroma }`.

## Invariants

- Both values are finite and non-negative; `minimum_scaler <= maximum_scaler`.
- Scaling never invents grain for an encoder that cannot emit it, and never
  overwrites a user's `film-grain` option.
- Detection results carry a creation time; the scaler's provenance records the
  inputs that produced the scaling, not just the numbers.

## Files

| Path | Responsibility |
|---|---|
| `core/sequence/noise_detector.rs` | per-scene VS graph and statistics |
| `core/sequence/noise_scaler.rs` | scaling math, encoder edits, restore |
| `models/sequence/noise_detector.rs` | config, data, default filters |
| `models/sequence/noise_scaler.rs` | bounds, baseline, `restore` |
| `vapoursynth/plugins/standard/plane_stats.rs` | the measurement primitive |
| `vapoursynth/plugins/vszip/wnnm.rs` | default denoiser |
