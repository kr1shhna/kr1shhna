# Hi, I’m Krish

I’m a sophomore at the University of North Texas. I build developer tools in Rust and benchmark how language models run on local hardware.

Lately I’ve been simulating how search agents choose what to read next. When several articles cite the same study, can an agent find more independent evidence by picking one source at a time?

## Featured projects

### [json-server-rs](https://github.com/kr1shhna/json-server-rs) · Rust

Turn a JSON file into a local REST API while you build a frontend. A single binary handles filtering, pagination, and persistent writes. I added indexes for exact matches so repeated queries can skip scanning the whole collection.

[Terminal demo](https://github.com/kr1shhna/json-server-rs/blob/main/docs/demo.gif) · [Benchmarks](https://github.com/kr1shhna/json-server-rs/blob/main/BENCHMARK.md)

### [ollama-kv-bench](https://github.com/kr1shhna/ollama-kv-bench) · Python

I tested how sharing the KV cache affects parallel requests on an Apple M5. With slots 0, 1, and 3 active, capped sharing raised median throughput by 72–94%. With slots 1, 2, and 3 active, it fell by 0.7–8.4%.

[View results](https://github.com/kr1shhna/ollama-kv-bench#metal-results) · [Reproduce the runs](https://github.com/kr1shhna/ollama-kv-bench/blob/main/REPRODUCE.md)

### [Badgepath](https://github.com/kr1shhna/badgepath) · JavaScript

How many more merged pull requests until your next Pull Shark badge? Badgepath estimates progress from public GitHub activity and displays it on a pixel-art card that GitHub Actions refreshes hourly.

[![Badgepath showing my progress toward Pull Shark, Galaxy Brain and Starstruck](https://kr1shhna.github.io/badgepath/card.svg?v=hourly)](https://kr1shhna.github.io/badgepath/)

[Check your badge progress](https://kr1shhna.github.io/badgepath/) · [Make your own card](https://github.com/kr1shhna/badgepath#publish-your-own-card)

## Open-source contributions

| Project | My contribution | Status |
| --- | --- | --- |
| [DotMap](https://github.com/drgrib/dotmap/pull/129) | Prevented converted keys from hiding methods like `get` when method protection is enabled. | Merged |
| [OpenAI Guided Diffusion](https://github.com/openai/guided-diffusion/pull/172) | Kept dropout masks consistent during checkpoint recomputation and tested gradients against a run without checkpointing. | Open |
| [PyTorch torchtune](https://github.com/meta-pytorch/torchtune/pull/3044) | Fixed a bug that silently reordered LoRA weights when exporting Qwen2 and Qwen3 adapters. | Open |

[All pull requests](https://github.com/search?q=is%3Apr+author%3Akr1shhna&type=pullrequests) · [Merged contributions](https://github.com/search?q=is%3Apr+author%3Akr1shhna+is%3Amerged&type=pullrequests)
