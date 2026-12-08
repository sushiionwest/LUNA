# LUNA

I wrote LUNA in Rust to see how far a Windows computer-use agent could get with hand-written computer vision and strict safety checks instead of throwing ML models at every screenshot.

The pipeline takes a command, checks it against a safety guard, captures the screen, runs hand-written CV (Sobel edge detection, connected-component rectangle detection, and classification by aspect ratio, area, and brightness), plans actions from simple rules, and executes mouse and keyboard input through a rate-limited safety layer. No ML frameworks, no GPU, and no async runtime, just seven small crates.

## Status: working prototype

What works today:

- The full pipeline compiles and runs end to end: `command -> safety check -> capture -> CV analysis -> action planning -> guarded execution`.
- Hand-written CV: Sobel edge detection, rectangle detection, and element classification (button, text field, icon, menu, window) from aspect ratio, area, and brightness (`src/ai/mod.rs`, `src/vision/ui_detection.rs`, `src/utils/image_processing.rs`).
- Safety layer: a compiled `RegexSet` blocklist for destructive commands (`format c:`, `rm -rf`, `diskpart`, `reg delete`, `mkfs`, `shutdown`), per-action bounds on text length, scroll distance, and wait time, plus rate limiting at 10 actions/sec and 100/min (`src/core/safety.rs`, `src/input/mod.rs`).
- Template-based character recognition scaffolding (`src/vision/text_recognition.rs`).
- Overlay and highlight data structures with an animation system (`src/overlay/`).
- 73 unit tests and 6 doc tests pass, and CI runs `cargo check --all-targets` and `cargo test` on every push.

What doesn't work yet:

- Screen capture is stubbed. `src/vision/screen_capture.rs` returns a synthetic test pattern instead of calling Windows GDI or DXGI, so the pipeline runs against that pattern rather than a live desktop.
- Input injection is stubbed. Validated actions pass the safety and rate-limit checks and get logged instead of calling `SendInput` (`src/input/mod.rs`).
- Detection thresholds are untuned. Fixed Sobel and brightness rules find few or no elements on the synthetic pattern without tuning, and real-world flat UIs and dark mode break fixed thresholds fast.
- No GUI. The binary is a terminal REPL.

The parts I wanted to learn from (the hand-written CV algorithms, the safety design, and the pipeline structure) are real and tested. Wiring up real GDI/DXGI capture and `SendInput` is the next step.

## Architecture

```text
src/
├── main.rs           REPL entry point (analyze, stats, free-text commands)
├── lib.rs            library API: init(), analyze_current_screen(), ...
├── core/
│   ├── mod.rs        Luna coordinator: command -> capture -> analyze -> validate -> execute
│   ├── safety.rs     SafetySystem: RegexSet command blocklist and action bounds
│   ├── config.rs     JSON config (safety, vision, input, logging sections)
│   └── error.rs      error types
├── ai/               screen analysis and rule-based action planning
├── vision/           screen capture (stub), UI detection, text recognition
├── input/            InputController: safety check + rate limit -> (stubbed) OS input
├── overlay/          visual feedback structures and animations
└── utils/            geometry, image processing (Sobel, threshold, crop), logging
```

Dependencies: `image`, `serde`, `serde_json`, `anyhow`, `log`, `regex`, and `dirs`, plus `env_logger` behind the optional `logging` feature.

## Build and run

Requires a stable Rust toolchain.

```bash
git clone https://github.com/sushiionwest/LUNA.git
cd LUNA
cargo build --release
cargo test
cargo run
```

The REPL accepts:

```text
analyze              capture and analyze the screen
stats                processing statistics
quit                 exit
<anything else>      treated as an automation command, e.g. "click the save button"
```

## History

This repo started in July 2025 as a sprawling prototype that also carried a parallel `candle` ML implementation whose dependencies never resolved, plus a stack of AI-generated marketing docs claiming benchmarks and releases that didn't exist. A year later in July 2026 I deleted all of that, kept the hand-written CV codebase that matched what I actually wanted to build, and fixed it until `cargo check` and all tests passed. Everything removed is still in git history.

## License

MIT. See [LICENSE](LICENSE).
