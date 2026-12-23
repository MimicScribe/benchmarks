# MimicScribe Benchmarks

Evaluation suites for the [MimicScribe](https://mimicscribe.app) meeting transcription pipeline.

| Benchmark | What it measures | Results |
|-----------|-----------------|---------|
| [Diarization](diarization/) | Speaker attribution accuracy on public corpora (AMI, Earnings-21, VoxConverse, SCOTUS) | [Results](diarization/results/RESULTS.md) |
| [Speaker Identity](speaker-identity/) | How often a returning speaker is matched to their saved profile, and how often someone gets the wrong name | [Results](speaker-identity/results/RESULTS.md) |
| [Live Transcription](live-transcription/) | Streaming window-stitch integrity — every stitch-point disagreement counted, words never silently dropped, content-word recall vs human transcripts, sentence punctuation | [Results](live-transcription/results/RESULTS.md) |
| [ASR Model Bake-off](asr-bakeoff/) | Dated September 2026 comparison of Parakeet Ultra, Parakeet v3/v2, Parakeet Unified, Cohere Transcribe and Granite Speech on the same corpus: word error, number fidelity, and two blind rubric judges, with a build-free reproduction | [Results](asr-bakeoff/RESULTS.md) |
| [Multilingual](multilingual/) | Word error rate in all 25 supported languages on FLEURS read speech, measured through the app; MimicScribe's spoken-form fine-tune vs stock Parakeet Ultra | [Results](multilingual/RESULTS.md) |
| [Meeting Assistant](meeting-assistant/) | Real-time briefing quality — talking points, action items, question detection, interpersonal awareness, long-meeting compaction | [Results](meeting-assistant/results/RESULTS.md) |
| [Context Retrieval](context-retrieval/) | Reference document retrieval + end-to-end hallucination safety across 15 document types — CRM, HTML, PDF, contracts, competitive intel, strategic plans | [Results](context-retrieval/results/RESULTS.md) |
| [Meeting Search](meeting-search/) | Semantic search across months of meetings — buried sub-topics, disambiguation, ASR noise tolerance, conversational vs formal phrasing | [Results](meeting-search/results/RESULTS.md) |
| [Screen Capture](screen-capture/) | Presentation pictures from shared windows: how many repeat a screen already captured, and how many faces are blurred before saving | [Results](screen-capture/RESULTS.md) |
| [Transform](transform/) | Selection-based text transformation quality — number/date/URL preservation, anti-injection from Reference Documents, voice matching, collision resilience | [Results](transform/results/RESULTS.md) |
| [Performance & Endurance](performance/results/RESULTS.md) | Physical memory footprint, 1× live CPU usage, back-to-back soak tests, 2-hour dual-channel endurance, and memory/CPU/Neural Engine contention on Apple Silicon | [Results](performance/results/RESULTS.md) |

**Background:** [fine-tuning Parakeet Ultra for spoken numbers](https://mimicscribe.app/blog/spoken-form-parakeet) and [local speech recognition compared](https://mimicscribe.app/blog/local-asr-bakeoff)
