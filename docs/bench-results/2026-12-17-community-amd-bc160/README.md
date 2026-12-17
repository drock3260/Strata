# Community benchmark on AMD BC-160 (8 GB HBM2, gfx1011)

Measured on 2026-12-17 with `tools/strata_bench.py` (suite 1, 3 runs per test, medians with ranges). Speeds are the engine's own timings; first-token times are measured by the client over HTTP. Speed only: no correctness check was run.

## Hardware and software

- GPU and VRAM: AMD BC-160 (`gfx1011`), 8 GB HBM2 (reported as "CPU only" by `strata_bench.py` because the script only probes `nvidia-smi` when attaching via `--url`)
- CPU: Intel(R) Xeon(R) CPU E5-2690 v4 @ 2.60GHz (14 cores, 28 threads); installed RAM: 80 GiB (`54.8 GiB` reported by script)
- Storage: `nvme0n1` INTEL SSDPEKNU020TZ NVMe
- GPU flags: `HSA_OVERRIDE_GFX_VERSION=10.1.1`, `STRATA_ATTN_PRE75=1`, `--vram-reserve-mib 256`, `--adapt-every 1`, `strata-vision` on CPU (`mmproj-BF16.gguf`)
- OS: Linux 6.8.0-155-generic; GPU driver: not read; CUDA (driver supports up to): not read
- Strata: project 0.1.82, commit not a git checkout; engine 0.1.82
- Background workloads: not recorded (GPU power limit/draw read above)

## Model and configuration

- Model and quantization: qwen4-35b-a3b-ud-iq4_xs
- Context: 32768 tokens; parallel slots: 1
- Settings: the install's own configuration, unchanged; thinking off for the suite; temperature 0

## Method

Run by `python tools/strata_bench.py` against the HTTP API of a Strata server (already running); model loading is not timed. One warm-up chat and a 1K prompt are discarded first. Every prompt starts with a unique tag, so the conversation cache cannot help the fresh-prompt tests.

- short chat: the three questions of `tools/ab_engine.py`, up to 100 new tokens, 3 runs
- 4K / 16K prompts: generated word lists sized by a calibration request, 24 new tokens, 3 fresh prompts each
- agent session: system prompt and four tools, then 5 turns that each add about 1500 words of a project file and continue from the model's own earlier answers (the way agent clients resend a conversation), 64 new tokens per turn, 3 sessions; the cache numbers come from the answer's usage (`cached_tokens`) and timings (`prompt_n`)
- concurrency (when run): N requests sent at the same moment, total tokens over the wall time of the burst, latency over all requests

## Results

| Configuration | Actual prompt tokens | Reused tokens | Generated tokens | Runs | Prompt tok/s median and range | Decode tok/s median and range | TTFT seconds median and range |
| --- | ---: | ---: | ---: | ---: | --- | --- | --- |
| short chat | 57 (54-62) | 0 | 100 (100-100) | 9 | not measured | 38.2 (36.1-45.5) | 1.12 (1.07-1.24) |
| 4K prompt, fresh | 4020 (4020-4020) | 0 (0-0) | 24 cap | 3 | 291.1 (290.9-291.1) | not measured | 13.85 (13.84-13.85) |
| 16K prompt, fresh | 16058 (16058-16058) | 0 (0-0) | 24 cap | 3 | 291.1 (268.3-291.3) | not measured | 55.21 (55.18-59.90) |
| agent session, follow-up turns | 15607 (15592-15610) at the last turn | see below | up to 64 | 3 | see below | 39.5 (37.3-42.5) | 14.50 (6.97-23.29) |

Ranges are the lowest and highest of the runs; `Runs` counts requests that returned a token.

### Agent session (conversation cache)

Cache hit over the follow-up turns: 71.3 % (71.3-71.3); earlier-turn tokens read again per session: 5 (5-5) (earlier turns that the cache did not hold; the 14819 (14819-14819) new tokens of the files are read once); first turn (nothing cached) first token: 3.97 s (3.72-4.01). Corpus: `repo_docs` (d287c4945316) [README.md, docs/HOW_IT_WORKS.md, docs/DETAILS.md, docs/INSTALL.md, docs/MODELS.md].

| Turn (run 1) | Prompt tokens | Reused | Read | Prompt tok/s | First token (s) | Decode tok/s |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 546 | 0 | 546 | 148.2 | 3.719 | 33.1 |
| 1 | 5686 | 557 | 5129 | 228.2 | 22.526 | 42.2 |
| 2 | 7212 | 5742 | 1470 | 212.0 | 6.974 | 40.8 |
| 3 | 10505 | 7274 | 3231 | 215.7 | 15.027 | 38.4 |
| 4 | 12630 | 10562 | 2068 | 182.3 | 11.386 | 41.6 |
| 5 | 15607 | 12681 | 2926 | 206.1 | 14.24 | 39.5 |

Per-request data: `results.json`. Engine log lines from the start: `engine-log-excerpt.txt` (when this run started the server).

## Correctness and limitations

Not measured: this is a speed suite. The conversation uses the model's own replies, so token counts differ a little between runs. Machine details come from the server, `nvidia-smi`/`rocm-smi` and the OS; background load is not recorded. Total time of the suite: 509 s.
