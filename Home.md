# PSSA

Plastic State-Space Architecture: a small attention-free language model research project in Rust. The layer replaces attention with a recurrence over a hyperbolic memory bank and a plastic write path, and trains on CPU, CUDA, or WebGPU.

## Quick start

```
git clone https://github.com/Sparticle62ops/pssa
cd pssa
cargo build --release
cargo run --release -- tui
```

## Documentation

- [Setup](https://github.com/Sparticle62ops/pssa/blob/main/docs/setup.md) — install, build, backends, datasets, checkpoints
- [Architecture](https://github.com/Sparticle62ops/pssa/blob/main/docs/architecture.md) — how the layer works
- [Benchmarks](https://github.com/Sparticle62ops/pssa/blob/main/docs/benchmarks.md) — results and methodology
- [CLI](https://github.com/Sparticle62ops/pssa/blob/main/docs/cli.md) — commands and options
- [TUI](https://github.com/Sparticle62ops/pssa/blob/main/docs/tui.md) — the terminal dashboard
- [TUI setup wizard](https://github.com/Sparticle62ops/pssa/blob/main/docs/tui-setup.md)
- [Experiments](https://github.com/Sparticle62ops/pssa/blob/main/docs/experiments.md) — dreaming, loss guard, memory capacity, world model
- [Converting models](Converting-Models) — turning a Hugging Face checkpoint into a PSSA checkpoint
- [Universal converter](https://github.com/Sparticle62ops/pssa/blob/main/docs/convert.md) — full converter reference
- [Contributors](https://github.com/Sparticle62ops/pssa/blob/main/docs/contributors.md) — building, testing, contributing
- [ModelMath](https://github.com/Sparticle62ops/pssa/blob/main/MODELMATH.md) — the math, in full
- [Contributing](https://github.com/Sparticle62ops/pssa/blob/main/CONTRIBUTING.md) — quick build/test/PR guide

## Community

- Website and blog: https://sparticle62ops.github.io/pssa/
- Weights on Hugging Face: https://huggingface.co/sparticle62/pssa
- Discord: https://discord.gg/9sqfKeqWYF

## License

Apache 2.0. See [LICENSE](https://github.com/Sparticle62ops/pssa/blob/main/LICENSE).
