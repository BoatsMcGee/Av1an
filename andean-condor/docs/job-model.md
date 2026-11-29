# Job model

## Models vs runtime

| | `models` | `core` |
|---|---|---|
| Purpose | persisted state | live behaviour |
| Value types | `Clone + Serialize + Deserialize + JsonSchema` | own `Decoder`, threads, child processes |
| Named | `Input`, `Output`, `Encoder`, `Scene`, `Condor` | `Input`, `Output`, `Encoder`, `Scene`, `Condor` |
| Validation | `Input::validate`, `Output::validate`, `Encoder::validate` | full setup, including opening sources |

Same names, different modules — read the `use` line when tracing a type.

`models::Condor<Data, Config>` is the whole saved job:

```rust
Condor { input, output, encoder, scenes, sequence_config }
```

`core::Condor` adds a `save_callback` and owns the opened `Input`.

## The generic slots

`Condor` is generic over two handlers:

| Trait | Bound | Meaning |
|---|---|---|
| `SequenceDataHandler` | `Default + Clone + Serialize + Send + Sync` | results, per scene |
| `SequenceConfigHandler` | `Default + Clone + Serialize` | settings, per job |

Each stage defines its own pair and accessor traits
(`TargetQualityDataHandler`, `ParallelEncoderConfigHandler`, …). A `Sequence`
takes only the bounds it needs, so unrelated stages cannot see each other's
data. The library's defaults are `DefaultSequenceData` and
`DefaultSequenceConfig`; a caller can substitute its own to add slots for its
own stages.

## Scene

```rust
Scene<Data> {
    start_frame: usize,   // inclusive
    end_frame: usize,     // exclusive
    sub_scenes: Option<Vec<SubScene>>,
    encoder: Encoder,     // per-scene override of Condor::encoder
    sequence_data: Data,  // every stage's results for this scene
}
```

Scene boundaries are always half-open frame ranges. Encoders are copied per
scene so probe and speed adjustments stay local.

## The Sequence trait

```rust
trait Sequence<Data, Config> {
    fn details(&self) -> SequenceDetails;                  // name, description, version
    fn validate(&mut self, &mut Condor) -> Result<((), Vec<Error>)>;
    fn initialize(&mut self, &mut Condor, Sender<SequenceStatus>, &Cancellation)
        -> Result<((), Vec<Error>)>;
    fn execute(&mut self, &mut Condor, Sender<SequenceStatus>, Cancellation)
        -> Result<((), Vec<Error>)>;
}
```

- `validate`: cheap checks, warnings. No indexing, no encoder runs.
- `initialize`: expensive setup that must happen after validation — indexing,
  VS cache warm-up, directory creation, Photon Noise table generation.
- `execute`: the work. Consumes the token by value; returns `Cancelled::Forced`
  after forced cleanup rather than reporting success.
- The `Vec<Error>` is a warning list, collected by `AndeanCondor` per phase.

`Sequences = Vec<Box<dyn Sequence<Data, Config>>>`. Order in the vector **is**
the pipeline order.

## Running a job

`DefaultAndeanCondor` implements `AndeanCondor`:

| Method | Behaviour |
|---|---|
| `validate` | validates input, output, encoders and every sequence |
| `process_one(i)` | validate → initialize → execute for sequence `i`, relaying progress |
| `process_all` | `process_one` for each sequence; stops admitting when cancelled |
| `load(path)` | `Ok(None)` if absent; error on malformed or incompatible JSON |

Progress is relayed by a thread per phase, producing
`SequenceProgressEvent { sequence_type, index, details, progress }`, where
`SequenceType` is `Validation | Initialization | Processing` and
`SequenceStatus` is either `Whole(Status)` or `Subprocess { parent, child }`.
`SequenceCompletion` carries the actual units: `Percentage`, `Scenes`,
`PassFrames`, `Passes`, `Frames`, `SceneQuality`, `FrameScore`, `Custom`.

## Persistence

- `Condor::save()` → `save_callback(condor.as_data())`.
- `Condor::save_data(path, model)` → pretty JSON to `{stem}.temp.{ext}` then
  `rename`, so a crash never leaves a half-written config.
- Saves are incremental: stages call the callback as results become durable
  (parallel encoding checkpoints per scene) so a killed job resumes.
- Saved results are **not** trusted on load; they are re-admitted against the
  current configuration. Identity, not timestamps, decides reuse. See
  [subsystems/provenance.md](subsystems/provenance.md).

## What the library does not do

The library never locks the saved job file, installs signal handlers, writes to
a terminal, or decides an exit code. A caller owns those: serializing access to
one job file, turning OS interrupts into `Cancellation::request`, rendering
progress events, and formatting errors.
