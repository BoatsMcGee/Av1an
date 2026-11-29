# Target Quality

Finds the quantizer that lands a perceptual metric inside a target range, per
scene, by encoding sampled frames and scoring them. Produces the quantizers the
encoder stage then uses.

## Config

```rust
TargetQualityConfig {
    metric: QualityMetric,          // VMAF, SSIMULACRA2, BUTTERAUGLI, XPSNR, CVVDP
    maximum_probes: u8,             // total probe passes per scene
    quantizer_range: (u32, u32),
    interpolators: (InterpolationMethod, InterpolationMethod), // for 3 and 4 probes
    input: Option<Input>,           // probe source (falls back to the encoder input)
    metric_input: Option<Input>,    // separate reference for scoring
    probing: TargetQualityProbing { strategy, statistic, encoder_options },
}
```

`metric.target_range` is the acceptance window; its midpoint is the search goal.
`is_inverse_metric()` flips the direction (Butteraugli: lower is better).

## Loop

```
for pass in 1..=maximum_probes:
    for each scene needing a probe:
        predict quantizer from history  ──▶ encode sampled frames at that q
                                        ──▶ score frames against the reference
                                        ──▶ record QualityPass
    stop a scene when a score is inside the target range
restore the best measured quantizer into scene.encoder
```

A scene needs a probe only when its history is exactly `pass - 1` entries long,
shorter than `maximum_probes`, and no recorded score already falls in the target
range. Scenes progress independently; a resumed scene with a longer history is
never pushed back into an earlier pass.

### Quantizer prediction

1. Bracket the target from recorded (quantizer, score) points.
2. Interpolate: 0–1 points → midpoint; 2 → linear; 3–4 → the configured
   methods; 5+ → whole-history PCHIP. Non-finite or out-of-range results fall
   back to bracketing linear, then the midpoint.
3. Round to the encoder's step: 1.0, or 0.25 for x264/x265 and SVT-AV1 builds
   with the quarter-step CRF capability.
4. Never re-test a quantizer already in the history; search outward from the
   midpoint if the predicted tick is taken.

### Frames and scoring

- `probing.strategy` selects frames inside the scene: `Whole`, `Skip { skip }`,
  or `Subset { position, length }` (`length` in frames or percent).
- The probe encoder strips the FFmpeg filter and psychovisual parameters: probes
  measure the unfiltered reference, and those options would distort the score.
- Probe frames are encoded through the normal dispatcher (`ParallelEncoder`, or
  `ZoneEncoder` when eligible) into
  `{scenes_directory}/Target Quality/{pass}/{scene_id}.{ext}`.
- Scoring goes through the shared driver, so the engine is chosen once — see
  [subsystems/metrics.md](../subsystems/metrics.md).

### Recorded result

```rust
QualityPass { provenance, backend, quantizer, scores, bitrate, started_on, completed_on }
```

`bitrate` is computed from the encoded bytes of the *selected* frames, not wall
time. `backend` names the implementation that actually produced the scores.

## Downstream stages

| Stage | Effect |
|---|---|
| Bitrate Optimizer | scenes whose measured bitrate exceeds `mean + σ·threshold` get their quantizer raised to the rounded scene average, capping outliers |
| Speed Scaler | maps each selected quantizer to a speed via the `speed_quantizers` knots (linear for 2 knots, natural cubic spline beyond), clamped and rounded |

Both rewrite `scene.encoder` and record provenance; both are no-ops without the
data they need.

## Files

| Path | Responsibility |
|---|---|
| `core/sequence/target_quality.rs` | loop, prediction, probe dispatch, selection |
| `core/sequence/bitrate_optimizer.rs` | bitrate outlier capping |
| `core/sequence/speed_scaler.rs` | quantizer → speed mapping |
| `models/sequence/target_quality/{mod,types}.rs` | config, metrics, strategies, statistics |
| `models/sequence/bitrate_optimizer.rs` | sigma threshold |
| `models/sequence/speed_scaler.rs` | knots and validation |
| `utils/interpolators/` | linear … PCHIP, shared curve code |
| `core/sequence/zone_encoder.rs` | single-process probe pass when eligible |
