---
title: "Compressing pre-tokenized LLM datasets 70% smaller without losing random access"
slug: "tokpack-seekable-token-compression"
date: "2026-12-10"
kind: "Engineering"
tags: "Rust, Compression, PyTorch, Benchmarks"
summary: "tokpack v0.1.0 compresses 200k-vocab uint32 FineWeb shards by 69.5% to 70.1% with O(1) 4K-token block seeking, beating seekable dictionary zstd by 20.5% and seekable UTF-8 zstd by 21.0%, while sustaining 52.1 M tok/s in a 4-worker PyTorch DataLoader."
read_time: "6 min"
metric: "70.1% / 52.1M"
metric_note: "tokpack cuts a 1.15 GB FineWeb o200k_base uint32 shard to 344.60 MB (4K seekable blocks) and sustains 52.13 M tok/s in a shuffled 4-worker PyTorch DataLoader."
repo_url: "https://github.com/sandy-sachin7/tokpack"
featured: "true"
---

Modern LLM tokenizers (`o200k_base` at 200k tokens, Llama-3 at 128k, Qwen at 152k, Gemma at 256k) outgrew `uint16`. Pre-tokenized training shards now sit on disk as raw `uint32` arrays, spending 32 bits on every token even though the actual entropy is under 10 bits per token.

Raw S3 storage costs around $23 per TB-month, so cloud storage bills alone rarely justify switching formats on a big cluster. The real bottleneck hits when you try to fit pre-tokenized corpora onto a 1 to 4 TB local NVMe drive, pull multi-hundred-GB shards onto a rented GPU box, or keep exact token-offset seeking without paying for runtime retokenization.

I built [tokpack](https://github.com/sandy-sachin7/tokpack) (`pip install tokpack`), a block-indexed lossless format in safe Rust with Python bindings, a read-only `np.memmap`-compatible view, and a PyTorch `DataLoader` dataset. Every `.tpk` shard supports O(1) block lookup, single-block decode, and full-stream SHA-256 verification.

## Why byte-plane splitting plus zstd fails on token IDs

The first baseline any storage engineer asks for is Blosc or Bitshuffle style byte-plane splitting followed by `zstd`. That works on smooth numeric arrays because adjacent integers share high bytes.

BPE token IDs are arbitrary discrete indices. Splitting a `uint16` or `uint32` token across separate byte planes breaks the joint token identity and destroys cross-token phrase matches.

On real FineWeb tokens (`o200k_base` and `gpt2`), byte-plane splitting plus `zstd_block_4k` made `uint16` 8.8% larger (`53.99 MB` versus `49.64 MB`), left `uint32` flat (`528.89 MB` versus `530.83 MB`), and made Python/C/C++ code 15.9% larger (`15.47 MB` versus `13.35 MB`).

## How tokpack compresses tokens inside 4K blocks

`tokpack`'s default codec (`bigram_lz`, `CodecId = 2`) operates directly on token IDs inside each independent block:

1. Frequency-ranked log-bucketed literals remap active vocabulary IDs by descending unigram frequency. The top 1,024 tokens code directly; rarer tokens code as `(sub_bucket, extra_bits)` in 10 to 23 bits instead of 32-bit escapes.
2. A tiered variable-K bigram table stores up to 64 common successors for hot prefix tokens. Compressed inside the shard header, the entire model section takes `~940 to 980 KB` on a 200k-vocab `uint32` shard (`2.4%` on a 32M-token shard, `< 0.3%` on a 1 GB shard).
3. Intra-block token-aligned LZ77 matches repeated 2-to-17-token phrases inside each block.
4. Four-way interleaved 32-bit rANS codes the event and distance streams into independent blocks indexed by a range-request-compatible footer `BlockIndex`.

## Adversarial baselines on FineWeb `o200k_base`

Measured on Linux x86_64 (AMD Ryzen 5 5600H, 6 cores / 12 threads, 22 GiB RAM) on a `129.18 MB` raw `uint32` FineWeb shard (`32,294,297` tokens, `150.30 MB` UTF-8, 4K blocks). All sizes use decimal megabytes (`1 MB = 10^6 B`) and include headers, block indexes, dictionaries, and models. Every codec passed full-stream SHA-256 verification.

| Codec | Size (MB) | % Raw `u32` | bits/tok | 1T Dec (M tok/s) | Seek p50 (ms) | Seekable |
| :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| `raw_u32` | 129.18 | 100.00% | 32.00 | 4400.09 | 0.0018 | Yes |
| `bitpack_raw` (18-bit) | 72.66 | 56.25% | 18.00 | 54.85 | 0.0756 | Yes |
| `zstd_block_4k` (l=3) | 59.42 | 46.00% | 14.72 | 201.92 | 0.0436 | Yes |
| `zstd_dict_block_4k` (l=19, 590 KiB dict) | 49.87 | 38.60% | 12.35 | 178.07 | 0.0501 | Yes |
| `utf8_zstd_dict_block_l19` (19 KB chunks, 590 KiB dict) | 49.80 | 38.55% | 12.34 | retok | - | Yes |
| `order0_shannon_bound` (ideal) | 45.58 | 35.28% | 11.29 | - | - | - |
| `zstd_whole` (l=19) | 44.50 | 34.45% | 11.02 | 140.95 | N/A | No |
| `utf8_xz` (whole UTF-8, preset=6) | 44.04 | 34.09% | 10.91 | retok | N/A | No |
| `xz_whole` (tokens, preset=6) | 40.02 | 30.98% | 9.91 | 25.19 | N/A | No |
| **`tokpack` (`bigram_lz`, 4K blocks)** | **39.34** | **30.46%** | **9.75** | **119.36** | **0.0670** | **Yes** |

At 1.15 GB scale (`288,522,240` `o200k_base` tokens), `tokpack` compresses to `344.60 MB` (`29.86%`, `9.55 bits/tok`) at 4K blocks and `341.31 MB` (`29.57%`, `9.46 bits/tok`) at 16K blocks, cutting size by 35.1% versus `zstd_block_4k (l=3)` (`530.83 MB`) and 13.2% versus non-seekable `zstd_whole (l=19)` (`397.04 MB`) while encoding 11x faster (`11.04s` versus `123.58s`).

## Where seekable UTF-8 catches up: source code

Testing only English web text hides a real boundary. Sweeping seekable UTF-8 `zstd -19` (590 KiB dictionary) across `16 KiB`, `64 KiB`, and `256 KiB` chunks versus matched `tokpack` block sizes (`4K`, `16K`, `64K` tokens) shows a clear split between prose and code:

| Corpus | UTF-8 `16 KiB` / `tokpack` 4K (MB) | UTF-8 `64 KiB` / `tokpack` 16K (MB) | UTF-8 `256 KiB` / `tokpack` 64K (MB) |
| :--- | ---: | ---: | ---: |
| FineWeb English (`32.29M` tok) | `49.80` / **39.34** (`-21.0%`) | `49.11` / **38.98** (`-20.6%`) | `48.65` / **39.02** (`-19.8%`) |
| Python and C/C++ code (`12.84M` tok) | `9.53` / **9.22** (`-3.3%`) | `8.94` / **8.83** (`-1.2%`) | `8.77` / **8.70** (`-0.8%`) |

On FineWeb English, 4K-block `tokpack` (`39.34 MB`) beats even `256 KiB` seekable UTF-8 chunks (`48.65 MB`) by 19.1%. On repetitive source code, `64 KiB` and `256 KiB` UTF-8 chunks beat 4K `tokpack` (`9.22 MB`) by 3.0% to 4.9% and land within 0.8% to 1.2% of matched `tokpack` block sizes. Non-seekable whole-file `utf8_zstd -19` drops further to `7.83 MB`.

On code corpora, `tokpack` does not win on raw size against large UTF-8 chunks. Its advantage there is exact token-offset seeking and skipping runtime retokenization (`183.4 M tok/s` decode versus `5.17 M tok/s` single-core `tiktoken`).

## DataLoader throughput and the nanoGPT `open_memmap` catch

Codec microbenchmarks are easy to game, so [benchmarks/bench_dataloader.py](https://github.com/sandy-sachin7/tokpack/blob/main/benchmarks/bench_dataloader.py) measures two real training access patterns on the `129.18 MB` FineWeb shard (1 warm-up pass + 3 timed repeats, bit-exact verified against `np.memmap`):

| Workload | `raw_memmap` (`129.18 MB`) | `zstd_block_4k` (`59.42 MB`) | `tokpack` (`39.34 MB`) |
| :--- | ---: | ---: | ---: |
| `DataLoader` (`shuffle=False`, 4 workers, `16 x 2048`) | `67.24 M tok/s` (`0.480s`) | `61.80 M tok/s` (`0.523s`) | `50.75 M tok/s` (`0.636s`) |
| `DataLoader` (`shuffle=True`, 4 workers, `16 x 2048`) | `66.13 M tok/s` (`0.488s`) | `62.96 M tok/s` (`0.513s`) | `52.13 M tok/s` (`0.619s`) |
| nanoGPT `get_batch` kept-open (`16 x 1024`) | `0.294 ms/batch` | - | `1.890 ms/batch` |
| nanoGPT `get_batch` open-per-batch (`16 x 1024`, cached) | `0.509 ms/batch` | - | `1.938 ms/batch` |
| nanoGPT `get_batch` open-per-batch (`16 x 1024`, `cache=False`) | - | - | `4.985 ms/batch` |

Measuring nanoGPT's exact `get_batch` pattern caught a real bug before `v0.1.0`. Karpathy's `train.py` recreates `np.memmap(...)` on every training step. Without caching, calling `tokpack.open_memmap` on every step re-parsed the `~960 KB` model section and added `3.1 ms/batch` (`4.985 ms` versus `1.890 ms`). Adding a PID-, fork-, and stat-safe bounded LRU cache inside `open_memmap` brought open-per-batch down to `1.938 ms/batch` (`8.34 M tok/s`).

## Hardening before `v0.1.0`

Before publishing wheels to PyPI, two more review findings went into `v0.1.0`:

- **Bounded-RAM Hugging Face sharding:** `encode_hf_dataset` originally accumulated rows in memory before calling `np.concatenate`. It now spools chunks to disk in bounded RAM, and `encode_hf_shards` streams arbitrarily large `IterableDataset` corpora directly into fixed-size `.tpk` shards.
- **Untrusted-input decoder hardening:** Auditing `TpkReader`, `FreqModel`, and `BigramLzModel` uncovered infallible 80 to 208 MiB allocations on crafted 85-to-140-byte headers with `vocab_size = 16_777_216`. All model, block, and range allocations now use `try_reserve_exact` / `try_reserve` with upfront minimum block-length checks, backed by a `cargo-fuzz` target (`fuzz_tpk_reader`) and 2,000 deterministic mutation cases in CI.

`tokpack v0.1.0` is live on [PyPI](https://pypi.org/project/tokpack/0.1.0/) with prebuilt wheels for Linux (`x86_64`, `aarch64`) and macOS (`arm64`) on Python 3.10 to 3.13:

```bash
pip install tokpack
pip install "tokpack[torch]"
```

Every benchmark table in this post can be reproduced from [benchmarks/bench_layer1.py](https://github.com/sandy-sachin7/tokpack/blob/main/benchmarks/bench_layer1.py) and [benchmarks/bench_dataloader.py](https://github.com/sandy-sachin7/tokpack/blob/main/benchmarks/bench_dataloader.py).
