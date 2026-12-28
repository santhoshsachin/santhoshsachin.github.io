---
title: "Seekable token compression for LLM shards: 21% smaller than dictionary zstd, 70% smaller than raw uint32"
slug: "tokpack-seekable-token-compression"
date: "2026-12-10"
kind: "Engineering"
tags: "Rust, Compression, PyTorch, Benchmarks"
summary: "tokpack v2.0.0 compresses 200k-vocab uint32 FineWeb shards 21.1% smaller than seekable dictionary zstd (70.1% smaller than raw uint32), adds zero-sidecar DOC1 pretraining, multimodal RVQ/VQ compression (CodecId = 3), and a 60.2 KiB gzipped browser WASM explorer."
read_time: "7 min"
metric: "21.1% / 70.1%"
metric_note: "tokpack cuts a 1.15 GB FineWeb o200k_base uint32 shard to 344.60 MB (29.86%), beats seekable dictionary zstd by 21.1% and rank-remapped ULEB128 + dictionary zstd by 8.7%, and shrinks a 19.00 GB (4.75B token) Colab corpus to 5.66 GB."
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

## Attribution ablation: how much is just frequency-rank remapping?

A fair objection to any custom token codec is whether a simpler pipeline (sort token IDs by descending corpus frequency, encode with ULEB128 varints, and feed 4K-token blocks into dictionary-trained `zstd -19`) captures almost all of the gain.

[benchmarks/bench_ablation.py](https://github.com/sandy-sachin7/tokpack/blob/main/benchmarks/bench_ablation.py) tests that exact baseline across three corpora (all sizes self-contained, including the zstd-compressed rank map, 590 KiB dictionary, and 8-byte/block footer index, SHA-256 verified):

| Corpus (4K seekable blocks) | `zstd_dict_4k` l=19 (MB) | `rank_remap + uleb128` raw (MB) | `rank_remap + uleb128 + zstd_dict` l=19 (MB) | **`tokpack` `bigram_lz` (MB)** | `tokpack` vs remapped `zstd_dict` |
| :--- | ---: | ---: | ---: | ---: | ---: |
| FineWeb English `o200k_base` (`129.18 MB` `u32`) | 49.87 | 53.18 | 43.09 | **39.34** | **-8.7%** (`-0.93 b/tok`) |
| FineWeb English `gpt2` (`67.11 MB` `u16`) | 45.42 | 54.14 | 43.31 | **39.30** | **-9.3%** (`-0.96 b/tok`) |
| Python and C/C++ code `o200k_base` (`51.36 MB` `u32`) | 10.35 | 21.12 | **9.13** | 9.22 | `+1.0%` (`+0.06 b/tok`) |

On natural language (`o200k_base` and `gpt2`), `rank_remap + ULEB128` explains roughly two-thirds of the gap over plain dictionary `zstd`, and `tokpack`'s bigram table, token-LZ77, and rANS coder cut another **8.7% to 9.3%** (`-0.93 to -0.96 bits/tok`). On repetitive source code, `rank_remap + ULEB128 + zstd_dict` edges 4K `tokpack` by 1.0% because `zstd` matches longer multi-line boilerplate than `tokpack`'s 17-token LZ cap.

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

Measuring nanoGPT's exact `get_batch` pattern caught a real bug before `v0.1.0`. Karpathy's `train.py` recreates `np.memmap(...)` on every training step. Without caching, calling `tokpack.open_memmap` on every step re-parsed the `~960 KB` model section and added `3.1 ms/batch` (`4.985 ms` versus `1.890 ms`). Adding a PID-, fork-, and stat-safe bounded LRU cache inside `open_memmap` brought open-per-batch down to `1.938 ms/batch` (`8.34 M tok/s`). While `1.94 ms` is `3.8x` slower than raw `np.memmap` (`0.51 ms`), both are noise against a real GPU training step of `100 to 500+ ms`.

## Larger-than-RAM cold-cache test (19.00 GB / 4.75B tokens on Google Colab)

Hot page-cache tests on a 129 MB shard always favor raw `np.memmap`. To test what happens when a corpus exceeds host RAM, [benchmarks/colab_cold_cache_nvme.ipynb](https://github.com/sandy-sachin7/tokpack/blob/main/benchmarks/colab_cold_cache_nvme.ipynb) ([Open in Google Colab](https://colab.research.google.com/github/sandy-sachin7/tokpack/blob/main/benchmarks/colab_cold_cache_nvme.ipynb)) builds a `19.00 GB` raw `uint32` corpus (`4,749,987,840` `o200k_base` tokens across 19 shards) on a Google Colab T4 VM (`2` vCPUs, `13.61 GB` host RAM, `252.95 GB` disk), evicts page cache via `posix_fadvise(POSIX_FADV_DONTNEED)` before cold repeats, and samples `500` random batches (`16 x 2048` = `16.38M` tokens, `num_workers=4`):

| Format | Stored Size | Cold Repeat 1 (true cold disk) | Cold Median (3 repeats) | Warm Median (3 repeats) |
| :--- | ---: | ---: | ---: | ---: |
| `raw_memmap` | `19.00 GB` (`100.0%`, exceeds RAM) | `0.96 M tok/s` | `12.97 M tok/s` | `21.57 M tok/s` |
| `zstd_block_4k` (l=3) | `8.74 GB` (`46.0%`) | `1.12 M tok/s` | `9.41 M tok/s` | `14.57 M tok/s` |
| **`tokpack` (`bigram_lz`, 4K)** | **`5.66 GB` (`29.8%`, fits in RAM)** | **`1.13 M tok/s` (`+17.7%`)** | `6.17 M tok/s` | `8.15 M tok/s` |

On true first-read cold persistent disk (Repeat 1), `tokpack` beat raw `np.memmap` by **+17.7%** (`1.13` versus `0.96 M tok/s`) by reading 70% fewer bytes. Once the cloud hypervisor cache warmed (Repeats 2 and 3), raw `np.memmap` led on a 2-vCPU VM (`12.97 to 21.57 M tok/s` versus `6.17 to 8.15 M tok/s`), though `6.17 M tok/s` still stays more than 100x ahead of GPU training consumption. `tokpack` is a storage, download, and egress format with a modest cold-disk edge, not a warm-cache throughput accelerator.

## Format independence, durability, and Megatron-LM migration (`v0.2.0`)

A file format backed by a single implementation from one author is a bus-factor risk for multi-terabyte corpora. Release `v0.2.0` addresses format trust and migration directly:

- **Standalone pure-Python reference decoder and golden vectors:** [reference/tpk_ref_decode.py](https://github.com/sandy-sachin7/tokpack/blob/main/reference/tpk_ref_decode.py) decodes both `CodecId = 1` and `CodecId = 2` using only the Python standard library (zero Rust, zero third-party packages), cross-verified in CI against 5 golden `.tpk` vectors in [tests/vectors/](https://github.com/sandy-sachin7/tokpack/tree/main/tests/vectors) and a formal [compatibility policy](https://github.com/sandy-sachin7/tokpack/blob/main/docs/COMPATIBILITY.md).
- **Crash-atomic writes and untrusted-input hardening:** `crates/core/src/writer.rs` writes to a sibling temp file, calls `flush()` and `sync_all()`, and atomically renames into place. All model, block, and range allocations use `try_reserve_exact` / `try_reserve` with upfront minimum block-length checks, backed by a `cargo-fuzz` target (`fuzz_tpk_reader`) and 2,000 deterministic mutation cases in CI.
- **Bounded-RAM Hugging Face sharding:** `encode_hf_dataset` spools chunks to disk in bounded RAM, and `encode_hf_shards` streams arbitrarily large `IterableDataset` corpora directly into fixed-size `.tpk` shards.
- **Lossless two-way Megatron-LM `.bin`/`.idx` converter:** `tokpack.megatron` (`megatron_to_tpk`, `tpk_to_megatron`) converts `MMIDIDX\x00\x00` `uint16` and `int32` shards to `.tpk` and back byte-for-byte while preserving exact `.idx` document boundaries.

`tokpack` is live at `v2.0.0` on [PyPI](https://pypi.org/project/tokpack/) (`cp310` + `cp311-abi3` wheels covering Python 3.10 to 3.14+ across Linux `x86_64`/`aarch64`, macOS `arm64`, and Windows `amd64`) and [crates.io](https://crates.io/crates/tokpack-core) (`tokpack-core 2.0.0`):

```bash
pip install tokpack
pip install "tokpack[torch]"
cargo add tokpack-core
```

## Coalesced HTTP, S3, and Hugging Face Hub streaming (`v1.0.0`)

`tokpack` ships a transport-agnostic `TpkBlockDecoder` in `tokpack-core` (zero new Cargo dependencies) paired with a stdlib `http.client` Keep-Alive range reader (`tokpack.open_remote`) that coalesces adjacent missing blocks into a single HTTP `Range` request, strips `Authorization` headers across redirect origins, verifies `ETag`/`If-Match` against mid-session overwrites, fails closed on `200 OK` Range-ignored responses, retries transient `429`/`5xx` errors with exponential backoff, and decodes payloads in Rust with the GIL released.

Measured with [benchmarks/bench_remote_range.py](https://github.com/sandy-sachin7/tokpack/blob/main/benchmarks/bench_remote_range.py) on the `129.18 MB` FineWeb `o200k_base` shard (`cache_blocks=0`, bit-exact verified):

| Workload | `raw_http_range` | `zstd_block_4k` (l=3) | `tokpack_remote` | `tokpack` vs raw |
| :--- | ---: | ---: | ---: | ---: |
| `16K` random windows (`100` windows, egress) | `6.554 MB` | `3.764 MB` | **`2.423 MB`** | **`-63.0%`** |
| `16K` windows at `50 MB/s` link | `8.81 M tok/s` | `11.12 M tok/s` | **`13.45 M tok/s`** | **`1.53x` faster** |
| `16K` windows at `100 MB/s` link | `14.05 M tok/s` | `14.47 M tok/s` | **`16.99 M tok/s`** | **`1.21x` faster** |
| `2K` unaligned windows (`200` windows, egress) | `1.638 MB` | `2.255 MB` (`+37.7%`) | **`1.451 MB`** | **`-11.4%`** |

On tiny unaligned `2K` windows crossing `4K` block boundaries (3x read amplification), `zstd_block_4k` transfers 37.7% more bytes than raw HTTP, while `tokpack` still saves 11.4%. On `16K` windows, `tokpack` cuts egress by 63.0% and beats raw HTTP throughput on both 50 MB/s and 100 MB/s links.

You can test `open_remote` directly against a public `32.29M`-token FineWeb shard on Hugging Face Hub ([SANTHOSHSACHIN/fineweb-tokpack-sample](https://huggingface.co/datasets/SANTHOSHSACHIN/fineweb-tokpack-sample), `129.18 MB` raw compressed to `39.34 MB` `.tpk`):

```python
import tokpack

url = "https://huggingface.co/datasets/SANTHOSHSACHIN/fineweb-tokpack-sample/resolve/main/fineweb_o200k_32m.tpk"
with tokpack.open_remote(url, cache_blocks=64) as shard:
    window = shard[1_000_000 : 1_016_384]  # bit-exact uint32 slice, no full download
    print(window.shape, shard.stats)
```

Live internet concurrency test from a Google Cloud Colab VM (`2` vCPUs, `28.9 MB/s` HF Hub link) against that public shard (`cache_blocks=0`, `16K`-token random windows, 100% bit-exact):

| Threads | Windows (`16K`) | HTTP Reqs | Egress (MB) | Raw `u32` (MB) | Saved | p50 (ms) | p95 (ms) | Agg M tok/s |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 10 | 10 | 0.24 | 0.66 | `-63.4%` | 248.7 | 303.5 | 0.05 |
| 4 | 40 | 40 | 0.97 | 2.62 | `-63.0%` | 228.0 | 494.4 | 0.18 |
| 8 | 80 | 80 | 1.94 | 5.24 | `-62.9%` | 214.3 | 293.0 | 0.35 |
| 16 | 160 | 160 | 3.90 | 10.49 | `-62.8%` | 215.4 | 315.6 | 0.65 |

End-to-end live GPU training on Google Colab **NVIDIA L4** (`121.8M`-param `o200k_base` GPT, `bf16`, `std=0.02` init, `50` steps x `4 x 1024`, all 50 batch tensors SHA-256 verified bit-exact across all arms):

| Arm | Time to 1st Step | Total Wall (`50` steps) | Local Disk | 50-Batch SHA-256 | Step 1 -> 50 Loss |
| :--- | ---: | ---: | ---: | --- | ---: |
| Remote `tokpack` (`4`-worker `DataLoader`) | `4.88s` | `20.31s` | `0.00 MB` | `5809b619177b18b3` | `12.34 -> 7.96` |
| Download `.tpk` + local `TpkMemmap` | `7.82s` | `19.54s` (`11.96s` train) | `39.34 MB` | `5809b619177b18b3` | `12.34 -> 7.96` |
| Local raw `uint32` `np.memmap` | `0.24s` | `12.00s` | `129.18 MB` | `5809b619177b18b3` | `12.34 -> 7.96` |

On a real L4 training loop, local `TpkMemmap` (`11.96s`) matched raw `np.memmap` (`12.00s`) at 30.5% of the disk footprint, and 4-worker HF Hub streaming started training in `4.88s` with zero local shard storage. `v1.0.0` also froze the `TPK1` wire contract with additive footer extensions: per-block IEEE CRC-32 (`0.0078 b/tok`) plus a 4-byte `metadata_crc32` covering `header || model_bytes`, verified on every partial and remote read in both Rust and the pure-Python reference decoder while keeping legacy `TPK1` shards readable indefinitely.

## `v2.0.0` Update

Release `v2.0.0` is live on [PyPI](https://pypi.org/project/tokpack/) (`tokpack 2.0.0`) and [crates.io](https://crates.io/crates/tokpack-core) (`tokpack-core 2.0.0`). It keeps the `TPK1` wire format backward compatible while adding four pieces needed for distributed pretraining, multimodal corpora, and zero-install inspection:

### Public OLMo-2 `dolma2-tokenizer` benchmarks (`OLMo-core` PR #1033)

To test `tokpack` outside FineWeb `o200k_base`, I benchmarked public AllenAI OLMo-2 `dolma2-tokenizer` shards alongside an integration PR in `OLMo-core` (`#1033`):

| Corpus (`dolma2-tokenizer`, `uint32`) | Raw (MB) | `tokpack` (MB) | vs Raw | vs Dict `zstd -19` | Remote / Verification |
| :--- | ---: | ---: | ---: | ---: | :--- |
| DCLM (`32M` tokens) | 128.00 | **38.20** | **-70.2%** | **-21.9%** | `1:1` HTTP Range requests, `-71.3%` steady-state egress, `64/64` `torch.equal` |
| StarCoder (`8M` tokens) | 32.00 | **7.31** | **-77.2%** | **-7.6%** | Lossless, SHA-256 verified |

### Zero-sidecar distributed pretraining (`DOC1`, native async `object_store`, `DistributedTpkLoader`)

- **Additive `DOC1` footer TLV:** Document boundaries live inside the `.tpk` footer instead of separate `.idx` sidecar files. This removes multi-file synchronization drift and supports FlashAttention-ready `mode="packed"` batches with exact `cu_seqlens` outputs.
- **Native Rust async prefetcher:** Built on `object_store`, the prefetcher overlaps range reads across blocks and workers. At `40 ms` RTT, it hits **`0.698 M tok/s` (`1.59 ms` p50, `37.3%` steady egress)** compared to `0.100 M tok/s` (`163.1 ms` p50) for raw HTTP Range reads.
- **Deterministic mid-epoch resume:** `DistributedTpkLoader` exposes `state_dict()` / `load_state_dict()` for bit-exact checkpoint resume across ranks.

### Multimodal discrete token codec (`CodecId = 3`: `MultimodalRvqRans`)

`v2.0.0` adds `CodecId = 3` (`MultimodalRvqRans`) for seekable lossless compression of multi-codebook audio and spatiotemporal video tokens, with O(1) `read_frames()` access:

| Modality | Shape (`uint32`) | Rate | vs Raw | vs Seekable `zstd -19` | Decode Speed |
| :--- | :--- | ---: | ---: | ---: | ---: |
| 2D Audio RVQ | `[100K, 8]` | `11.42 b/tok` | **2.80x** | **-20.0%** | `352.3 M tok/s` |
| 3D Video VQ | `[2K, 16, 16]` | `2.74 b/tok` | **11.68x** | **-15.2%** | `496.8 M tok/s` |

### Zero-backend browser WASM explorer

You can inspect `.tpk` headers, metadata CRC-32, `DOC1` document counts, per-block entropy heatmaps, and decode O(1) token windows directly in the browser using the Rust WebAssembly explorer (`60.2 KiB` gzipped, no backend server): [santhoshsachin.github.io/tokpack/](https://santhoshsachin.github.io/tokpack/). It supports both local files via `File.slice()` and CORS-enabled remote URLs via HTTP Range requests, including the public Hugging Face FineWeb shard.

## What we tested and ruled out at 50M scale: compressed-domain training (Layer 2)

A natural follow-up question is whether you can skip decompression and train the LLM directly on compressed token representations without losing model quality. To test that cleanly before building custom training kernels, [research/layer2_compressed_training/colab_layer2_bpb_vs_flops.ipynb](https://github.com/sandy-sachin7/tokpack/blob/main/research/layer2_compressed_training/colab_layer2_bpb_vs_flops.ipynb) runs a FLOP-matched 3-arm comparison on an NVIDIA L4 (`bf16`, ~50M parameters, `TARGET_FLOPS = 2.00e+16`), evaluating exact byte-level BPB on identical held-out FineWeb UTF-8 bytes:

| Arm | Param Count | Seq Reduction | Peak VRAM (GiB) | Wall Time (s) | Bytes/s | Val BPB @ 2e16 FLOPs |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Arm A (Baseline `gpt2` BPE) | 51,430,400 | baseline | 7.35 | 1189.3 | 209,752 | **1.5998** |
| Arm B (Bigram Super-Tokens, `K=16,384`) | 59,819,008 | -23.9% | 8.98 | 1239.5 | 233,199 | 1.7148 |
| Arm C (2-Token Patch GPT) | 53,956,096 | -50.0% | 6.70 | 1389.4 | 250,033 | 1.7359 |

Both naive compressed-domain methods failed the zero-quality-loss bar at 50M scale. Arm B added `8.39M` sparse embedding and LM-head parameters (`+22.2%` VRAM) that stayed under-trained at `2e16` FLOPs (`+0.1150` BPB worse). Arm C delivered the hardware win (`-8.8%` VRAM, `+19.2%` byte throughput), but halving backbone compute per token with a fixed 2-token stride cost `0.1361` BPB on a capacity-limited model. That result confirms the right boundary for `tokpack`: lossless Layer 1 storage and streaming (`0.0000` BPB loss), leaving tokenization and dynamic entropy-gated architectures as a separate research problem.

Every benchmark table in this post can be reproduced from [benchmarks/bench_layer1.py](https://github.com/sandy-sachin7/tokpack/blob/main/benchmarks/bench_layer1.py), [benchmarks/bench_ablation.py](https://github.com/sandy-sachin7/tokpack/blob/main/benchmarks/bench_ablation.py), [benchmarks/bench_dataloader.py](https://github.com/sandy-sachin7/tokpack/blob/main/benchmarks/bench_dataloader.py), [benchmarks/bench_remote_range.py](https://github.com/sandy-sachin7/tokpack/blob/main/benchmarks/bench_remote_range.py), [benchmarks/colab_cold_cache_nvme.ipynb](https://github.com/sandy-sachin7/tokpack/blob/main/benchmarks/colab_cold_cache_nvme.ipynb), and [research/layer2_compressed_training/colab_layer2_bpb_vs_flops.ipynb](https://github.com/sandy-sachin7/tokpack/blob/main/research/layer2_compressed_training/colab_layer2_bpb_vs_flops.ipynb).
