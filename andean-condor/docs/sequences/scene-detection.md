# Scene Detection

Fills `Condor::scenes` with half-open frame ranges and copies
`Condor::encoder` into each scene as its starting encoder.

## Methods

| Method | How | Notes |
|---|---|---|
| `None` | fixed-length chunks | `minimum_length` / `maximum_length` only |
| `AVSceneChange` | `av_scenechange` cost analysis | `Fast` or `Standard`; min/max scene length |
| `TransNetV2` | ONNX model | 48×27 RGB tiles, 100-frame windows, stride 50 |

Both detecting methods honour `minimum_length` (frames) and `maximum_length`
(frames, default derived from `DEFAULT_MAX_SCENE_LENGTH_SECONDS`).
`save_scores` optionally stores per-frame scores in `SceneDetectorData`; it is
off by default because scores flood the saved JSON.

### TransNetV2 pipeline

```
Input ──▶ FrameFeed (raw planes) ──▶ 48×27 RGB tile ──▶ 100-frame window
                                                            │
                        middle 50 predictions ◀──────────────┘
                        runs above threshold → cuts
```

- `transnetv2/preprocess.rs` has two tile builders (av-decoders `Frame` and
  `RawFrame`) that are tested against each other.
- `transnetv2/model.rs` resolves the model from an env override, the bundled
  layout beside the executable, or the user cache — never a runtime download.
- Model absence is a configuration error with the install script named
  (`scripts/install-transnetv2-model-*.{sh,ps1}`).

## Resume

`execute` checks the last scene: if it ends at the last frame, detection is
skipped. Otherwise it seeks to that frame and appends, so an interrupted run
continues rather than restarting. `SceneDetectorData` keeps the scores and the
detector version that produced them.

## Separate input

`SceneDetectorConfig::input` lets detection read a cheaper source (e.g. a
downscaled copy). Frame-count mismatches are warnings at `initialize`; a caller
may recover by appending time-altering filters from the main input.

## Files

| Path | Responsibility |
|---|---|
| `core/sequence/scene_detector.rs` | detection, resume, scene construction |
| `core/sequence/scene_detector/transnetv2/mod.rs` | windowing and cut extraction |
| `core/sequence/scene_detector/transnetv2/model.rs` | model lookup, ONNX session |
| `core/sequence/scene_detector/transnetv2/preprocess.rs` | YUV → RGB tile |
| `models/sequence/scene_detector.rs` | method, lengths, scores |
| `models/scene.rs` | `Scene`, `SubScene` |
