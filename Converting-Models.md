# Converting models

`pssa convert` turns a Hugging Face LLM checkpoint into a PSSA checkpoint.

```
pssa convert <model-or-dir> <config.json> <out.v6> [--target compact|source-width] [--seed N]
```

Supported: classic dense decoder families (Qwen3 dense, Llama, Mistral, Qwen2, Mixtral, Gemma, Phi-3, GPT-2). The converter detects the family, transposes and maps every weight, and emits a loadable PSSA checkpoint.

Not supported: hybrid linear-attention models (Qwen3.5 / 3.6 / 3.8) are rejected with a clear error instead of producing a broken checkpoint.

A converted model is a student initialized from the teacher, not a drop-in with identical outputs: distill afterwards to recover quality. See the [distillation trainer design](https://github.com/Sparticle62ops/pssa/blob/main/docs/distill-trainer.md).

Full reference: [docs/convert.md](https://github.com/Sparticle62ops/pssa/blob/main/docs/convert.md).
