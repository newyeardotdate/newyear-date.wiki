# Welcome to newyear.date Wiki

> **Start every file fresh. Locally in your browser.**  
> **100% Free Forever · 0.00 Bytes Uploaded · 609+ Browser-Local Tools + Offline WebGPU AI**

- **Live Workspace:** [https://newyear.date](https://newyear.date)
- **Spatial Studio:** [https://newyear.date/studio](https://newyear.date/studio)
- **Vibe Workflow Builder:** [https://newyear.date/studio#view=vibe](https://newyear.date/studio#view=vibe)
- **NewYear AI (Offline Hybrid RAG):** [https://newyear.date/studio#tab=ai](https://newyear.date/studio#tab=ai)
- **Engineering & Playbook Blog:** [https://newyear.date/blog](https://newyear.date/blog) · [RSS Feed](https://newyear.date/rss.xml)

---

## Why newyear.date Exists

Most online converters upload private documents to remote servers, require accounts, add watermarks, or lock basic exports behind daily quotas. **newyear.date** runs every tool strictly inside your browser tab using **Web Workers, WebAssembly (WASM), IndexedDB, Web Crypto, and optional WebGPU** — meaning anyone can use and utilize all **609+ utilities completely free** with verifiable `0.00 Bytes Sent`.

---

## Feature & Architecture Overview

| Area | Local Engines | Key Capabilities |
| :--- | :--- | :--- |
| **PDF & OCR** | `pdf-lib`, `Tesseract.js` | Merge, split, rotate, watermark, raster-redact, `<200 KB` shrink, multi-language offline OCR & searchable PDFs |
| **Images & Vision** | `OffscreenCanvas`, `@huggingface/transformers` (`RMBG-1.4`) | HEIC/AVIF/WebP/PNG/JPG conversion, batch social crops, EXIF & GPS scrubbing, WebGPU AI cutout |
| **Media & Subtitles** | `@ffmpeg/ffmpeg`, `Whisper-tiny` | Natural-language FFmpeg clip planning (`9:16`, trim, GIF, MP3/WAV) & local `.srt`/`.vtt` transcription |
| **Big Data & SQL** | `@duckdb/duckdb-wasm` | Zero-copy `BROWSER_FILEREADER` mounting for 100 MB+ CSV/Parquet + read-only Natural-Language-to-SQL Studio |
| **Security & Vaults** | `window.crypto.subtle`, `fflate` | 600,000-round PBKDF2 + AES-256-GCM `.forgevault` encryption, SHA-256/512 checksums, ZIP inspector |
| **Vibe Workflows** | `tool-ports.ts`, `vibe-planner.ts` | Plain-English Prompt-to-Dashboard pipeline generator with auto-bridging & stateless `#r=` URL sharing |
| **Offline Hybrid RAG** | `MiniSearch`, `all-MiniLM-L6-v2`, `@mlc-ai/web-llm` | `<5 ms` BM25 + IndexedDB vector retrieval + opt-in Qwen 2.5 / Llama 3.2 WebGPU chat with Zod action contracts |

---

## How to Verify Zero Uploads Yourself

1. Open [https://newyear.date/studio](https://newyear.date/studio) in your browser.
2. Open **DevTools → Network** (or watch the live **`0.00 Bytes Sent`** telemetry badge in the top bar).
3. Drop any PDF, photo, CSV, or text file and run any tool — confirm **0 outbound upload requests** leave your machine.

---

## Community & Contributing

- **Request a Free Local Tool:** [Open a Tool Request Issue](https://github.com/newyeardotdate/newyear-date/issues/new?template=tool-request.md)
- **Report a Bug:** [Open a Bug Report](https://github.com/newyeardotdate/newyear-date/issues/new?template=bug-report.md)
- **Contributing Guide:** See [`CONTRIBUTING.md`](https://github.com/newyeardotdate/newyear-date/blob/main/CONTRIBUTING.md)
- **Security Disclosures:** See [`SECURITY.md`](https://github.com/newyeardotdate/newyear-date/blob/main/SECURITY.md) or email `hello@newyear.date`
