# Hi, I’m Krish

I’m a sophomore at the University of North Texas interested in AI research, systems engineering, and the relationship between machine learning and human reasoning.

When several articles cite the same study, how do we decide what to read next? I use simulations to see whether search agents find more independent evidence when they choose each source based on what they’ve already learned.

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

### Selected merged pull requests

| Pull request | What changed |
| --- | --- |
| [Rust · Cargo #18015](https://github.com/rust-lang/cargo/pull/18015) | Helped land [@pveierland](https://github.com/pveierland)’s optimization, split into commits by [@epage](https://github.com/epage). Cargo now skips walking the dependency graph when it has no dependency file to write. |
| [NetworKit #1995](https://github.com/networkit/networkit/pull/1995) | Replaced assertions in the Mocnik graph generator with runtime checks. Invalid inputs that could crash a release build now raise a Python `ValueError`. |
| [Microsoft TypeChat #599](https://github.com/microsoft/TypeChat/pull/599) | Fixed a mismatch between Zod and generated TypeScript so both accept an empty string as a numeric key when a schema uses `readonly` or `default`. |
| [rangemap #134](https://github.com/jeffparsons/rangemap/pull/134) | Fixed `union()` so adjacent ranges like `0..5` and `5..10` merge into `0..10`, matching the union operator. |
| [Paperless-AI #1212](https://github.com/clusterzx/paperless-ai/pull/1212) | Fixed a folder watcher that stopped at the first unreadable file. It now imports the remaining documents and retries the skipped file on the next scan. |

[All merged contributions](https://github.com/search?q=is%3Apr+author%3Akr1shhna+is%3Amerged+is%3Apublic+-user%3Akr1shhna&type=pullrequests) · [All pull requests](https://github.com/search?q=is%3Apr+author%3Akr1shhna&type=pullrequests)
