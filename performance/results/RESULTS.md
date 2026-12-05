# MimicScribe Performance & Endurance Benchmark Results

Speech capture, echo cancellation, Parakeet transcription, speaker diarization, VAD, and embeddings run on your Mac. Text-based AI features run on Gemini via our open-source proxy by default, or on a local model or endpoint you configure. See [Performance & Memory](https://mimicscribe.app/docs/performance) for product-level guidance.

- **Measured:** `2026-12-05` (`parakeet-transcriber` commit `a976dbcdc`, Release build, offline mode)
- **Hardware / OS:** Apple M1 Max (10-core, 32 GB RAM), macOS 27.0
- **Shipping post-stop configuration:** In-process parallel mic and system-audio processing when no other recording is active (dropping to serial under concurrent capture or memory pressure), with isolated helper processes for file imports and post-stop retries.

## Post-Stop Speed & Memory (`2026-12-05`)

All tests below ran two-channel replay streams with live speech recognition, diarization, and echo cancellation active together.

| Test | Replays / Speed | Stop-to-Saved | Memory | Integrity |
|---|---|---:|---|---|
| **15-minute meeting** | 3-run median, 4× speed | **2.39 s** (2.33–2.40 s) | 1,175 MB peak RSS | 0 lost audio, SQLite `quick_check` OK |
| **Back-to-back 3 × 5-minute soak** | 3 consecutive meetings in one process, 4× speed | **1.89 / 2.42 / 2.42 s** | Settled `phys_footprint` **213 → 155 → 218 MB** (+5 MB M1→M3; peak 480 MB) | 0 lost audio, SQLite `quick_check` OK |
| **2-hour continuous endurance** | Single run, 2× speed (11 speakers, 35,854 words) | **19.30 s** | **290 MB** `phys_footprint` after save (604 MB at Stop); 2,258 MB peak RSS | 0 lost audio, nominal thermals, SQLite `quick_check` OK |

### 2-Hour Endurance Progression (Same Two-Channel Audio Bed, 2× Speed)

| Date | Configuration | Stop-to-Saved | Memory Notes |
|---|---|---:|---|
| 2026-11-30 | Isolated post-stop helper | 56.7 s | 715 MB `phys_footprint` after save; 1,813 MiB parent max RSS |
| 2026-11-30 | In-process post-stop | 33.7 s | 464 MB settled `phys_footprint`; 2,521 MiB parent max RSS |
| **2026-12-05** | **Single-process parallel post-stop (shipping)** | **19.30 s** | **290 MB `phys_footprint` after save; 2,258 MB peak RSS** |

## Contention & Concurrency Tests (`2026-12-05`, Single Run Each)

| Test | Conditions | Result |
|---|---|---|
| **Simultaneous instances (2 × 10 min, 4×)** | Two isolated app instances recording concurrently | **2.39 s** and **2.97 s** stop-to-saved; 1,060 MB and 1,050 MB peak RSS; 0 lost audio |
| **Memory pressure (5 min, 2×)** | 4,096 MB background RAM consumer + macOS memory-pressure warning pulses | **1.98 s** stop-to-saved; 948 MB peak RSS; 0 lost audio |
| **Neural Engine & CPU contention (10 min, 4×)** | 3 background Neural Engine loops + 4 CPU burn loops vs uncontended baseline | **2,862 words** vs **2,865 baseline**; 45.86 s stop-to-saved (1.88 s uncontended); 1,129 MB peak RSS; 0 lost audio |

## Dated Baseline Measurements (Unchanged Since Measurement)

| Metric | Value | Measured |
|---|---|---|
| Idle memory (`footprint -p`, 90 s idle with database) | **239 MB** `phys_footprint` (peak 250 MB) | 2026-11-26 |
| Live two-channel `phys_footprint` (steady state) | **592–603 MB** (warmup peak 734 MB) | 2026-11-26 |
| Live two-channel CPU usage (1× real time, idle desktop, no network) | **33% median** (**38% mean**) of 1 core (~3–4% of a 10-core machine) | 2026-11-26 |
| First-launch Neural Engine model compile (empty cache) | **26.7 s** (one-time) | 2026-11-25 |

## Methodology & Caveats

- **Accelerated replay vs real time:** Stress tests ran at `2×` and `4×` audio speed to compress hours of runtime and increase live CPU/Neural Engine load. Accelerated runs produce slightly higher live peak RSS and queue pressure than `1×` real-time calls, while CPU utilization during a `1×` call is quoted directly from the `2026-11-26` real-time run.
- **Single-run vs repeated runs:** The 15-minute result reports the median and full min–max range of 3 interleaved runs. The 2-hour endurance, 3×5-minute soak, and contention runs are single runs each and are labeled as such.
- **Run-to-run live replay variance:** Live replay boundaries shift slightly with wall-clock scheduling between runs, producing small word-count variations under heavy contention (2,862 vs 2,865 words in the 10-minute contention test) with zero dropped WAV audio on disk.
- **Local memory inspection:** While MimicScribe is running on macOS, `footprint $(pgrep mimicscribe)` prints the exact `phys_footprint` Mac activity tracking uses alongside the separate file-backed Neural Engine weight region.
