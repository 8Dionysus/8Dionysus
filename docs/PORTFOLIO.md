# Selected work

[Back to the profile](../README.md#what-we-build)

**Deployed** links to a public experience. **Proven** points to a specific result with checks you can inspect or repeat. **Experimental** covers prototypes, including local studies. Each label applies only to the work described.

## Backend

The [Tree of Sophia query engine](https://github.com/8Dionysus/Tree-of-Sophia/tree/main/rust/crates/tos-access) lets a person and an agent ask the same question through the CLI, HTTP or MCP. Each answer can carry a route back to the source passage. [Run a local query](https://github.com/8Dionysus/Tree-of-Sophia/tree/main/access#native-runtime).

## Frontend

**Deployed** · [Explore Zarathustra](https://treeofsophia.com/zarathustra/). Open a card, follow a quotation to its passage and compare readings side by side. The [TypeScript client](https://github.com/8Dionysus/Tree-of-Sophia/tree/main/access/web) uses shared Rust rules compiled to WebAssembly.

## Web

**Deployed** · [Try 11 business demos](https://maister.work/#biz-templates). Explore a booking calendar, a storefront or a service company's CRM with sample data. The gallery runs on JavaScript and Cloudflare Workers.

## Mobile

**Proven** · [Time Tracker](https://github.com/8Dionysus/not-ai-time-tracker) records sessions offline using Kotlin, Jetpack Compose and Room. The [October 2026 regression run](https://github.com/8Dionysus/not-ai-time-tracker/blob/main/docs/JOURNAL_PUBLIC_MERGE_2026_10_16.md#fresh-post-merge-regression) passed 168 core and 136 app tests on the JVM.

[Tree of Sophia for Android](https://github.com/8Dionysus/Tree-of-Sophia/tree/main/access/android) packages a searchable library and research notebooks in a Kotlin app with WebView. It opens in airplane mode.

## AI and agents

Use the [Python SDK](https://github.com/8Dionysus/aoa-sdk) to find skills and hand off work. [Session memory](https://github.com/8Dionysus/aoa-session-memory#try-it) lets you trace a decision back to the exchange behind it. The [local inference setup](https://github.com/8Dionysus/abyss-stack/blob/main/docs/runtime/ARCHITECTURE.md#3-inference-layer) runs GGUF models with llama.cpp and serves embeddings with OpenVINO Model Server.

## Data and knowledge

[One source collection](https://github.com/8Dionysus/aoa-kag) supports three ways to find material. Search for exact words with SQLite FTS, similar passages with Qdrant or connected records with Neo4j. [How the indexes stay in sync](https://github.com/8Dionysus/abyss-stack/blob/main/docs/runtime/ARCHITECTURE.md#1-storage-layer).

## Infrastructure

[Abyss Stack](https://github.com/8Dionysus/abyss-stack/tree/main/mechanics/runtime-lifecycle) starts and stops local services with rootless Podman and systemd user units. [Operator commands](https://github.com/8Dionysus/abyss-stack/tree/main/scripts) cover setup, health checks and recovery.

## Graphics and simulation

- **Experimental** · *Lights*. Python calculated a kinetic sculpture's geometry once. C++ with Cairo and JavaScript with Canvas rendered the same 144 frames side by side, so the differences in line and light could be judged in motion.
- **Experimental** · *A dive into Jupiter*. Pick a latitude and a local time, then descend through the clouds. WebGL 2 shaders use solar positions from JPL Horizons to light the planet and the descent.

Both studies are local. The renders and interactive demo are unpublished.

## Audio and video

- **Experimental** · [AoA Editing](https://github.com/8Dionysus/aoa-editing) lets an editor review a proposed cut, render it with FFmpeg and keep an editable Kdenlive timeline.
- **Experimental** · A local Python audio tool follows the harmonics of a pitched sound to isolate it from a mix. Tests include a synth pad and an arpeggio. Overlapping hi-hats still cause false detections in the accompanying sound analysis.

## Research

**Proven** · [Who says *Wiederkunft*?](https://github.com/8Dionysus/Tree-of-Sophia/blob/main/polyglot-modules/julia/research/NOTES.md#a-word-can-preserve-the-mode-of-speech-and-lose-the-speaker) In chapter III.13, Zarathustra and his animals use the same word. Grouping by chapter and word loses the distinction between speakers. [Repeat the Julia experiment](https://github.com/8Dionysus/Tree-of-Sophia/tree/main/polyglot-modules/julia#run-and-verify).
