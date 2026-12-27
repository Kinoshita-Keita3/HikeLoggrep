# HikeLoggrep (Portable Core / Free Edition)

🌐 [日本語 (Japanese)](./README.md)

> **Note**: This document is an English translation of the Japanese original. In the event of any discrepancy or conflict in interpretation, the Japanese version ([README.md](./README.md) / [LICENSE](./LICENSE)) shall prevail.

A portable, high-speed log investigation tool specialized in fast grep search and line-boundary display.

![HikeLoggrep 26.09 GB Real Log Search](./docs/screenshot.png)

* 🌐 **Try it now in your browser (Portable HTML)**: [https://kinoshita-keita3.github.io/HikeLoggrep/hike-loggrep-portable.html](https://kinoshita-keita3.github.io/HikeLoggrep/hike-loggrep-portable.html)
  * *Tip: Right-click the link and choose "Save link as..." (or press `Ctrl+S` on the opened page) to run it standalone in offline or air-gapped environments.*
* 📖 **Introduction Page**: [https://kinoshita-keita3.github.io/HikeLoggrep/en/](https://kinoshita-keita3.github.io/HikeLoggrep/en/)

## Supported Encodings & Formats
* **Supported Encodings**: **UTF-8** / **Shift_JIS** (mixed & auto-conversion supported)
* **Supported Formats**: Plain text (`.log` / `.txt` / `.csv`, etc.), compressed logs (Browser & GUI editions)
  * **`.gz` (including `.tar.gz`)**: Streaming decompression and search via `DecompressionStream('gzip')` (**supports >8 GB files** via GNU tar base-256, with optional structure scan & path filter).
  * **`.zip`**: Streaming decompression and search for Stored (uncompressed) and Deflate entries, including multi-file and Data Descriptor archives (**up to 4 GB**; ZIP64, password-protected, and nested archives are not supported). **ZIP path filter** (`.zip` only) lets you decompress and search only matching paths.
  * **Unsupported**: `.7z` / `.rar` / `.bz2` / `.xz` / `.zst`, etc. (*Note: Decompression incurs CPU cost, making it slower than uncompressed reads.*)

## System Requirements (Browser / GUI)
* **Supported Browsers** (WASM SIMD128 + Web Worker):
  * **Chrome / Edge**: 91 or later
  * **Firefox**: 89 or later
  * **Safari**: 16.4 or later
* **Environment**: Serverless / Offline capable
* **Recommended Memory**: 256 MB+ free RAM (While WASM heap is fixed at ~12.2 MB, 256 MB+ total free RAM is recommended for browser UI, DOM, and file read buffers)

## Usage
1. **Browser Edition (`hike-loggrep-portable.html`)**: Open the page, drop (or select) a log file, enter your search keyword or regex, and click "Search" (save via right-click for offline personal evaluation).
   * **Archive Filtering (`.zip` / `.tar.gz`)**: For `.zip`, a collapsible 5-level folder tree appears immediately; click items or use the regex path input + "Check Path" to filter targets. For `.tar.gz`, the structure is automatically cached after a search for fast re-filtering.
2. **Windows / Linux GUI Edition**: Download `hike-loggrep-prod.exe` (Windows) or `hike-loggrep-linux` (Linux; run after `chmod +x hike-loggrep-linux`) from [Releases (v1.2.0)](https://github.com/Kinoshita-Keita3/HikeLoggrep/releases/tag/v1.2.0) (or `bin/`) and launch directly.

## Regex Pattern Examples
| Use Case | Regex Pattern |
| :--- | :--- |
| Errors & Warnings | `ERROR\|WARN\|FATAL\|Failed` |
| Case-insensitive anomalies | `error\|warn\|fail\|exception` |
| IPv4 Addresses | `\b\d{1,3}(\.\d{1,3}){3}\b` |
| Timestamps (YYYY-MM-DD HH:MM:SS) | `\d{4}-\d{2}-\d{2}\s+\d{2}:\d{2}:\d{2}` |
| 5+ digit numbers (IDs, ports, timestamps, etc.) | `\d{5,}` |

## Benchmark Results
* **100 GB Log Search (Engine Only)**: **18.41 sec** / **5,563.6 MB/s** / **1% hit rate, 17.92M hits** / **Fixed 12.2 MB RAM (0 B growth)**
  * *Measured by feeding 4 MB chunks continuously in memory (actual file reads are bounded by disk I/O speed).*
* **Real File Read ([logpai/loghub](https://github.com/logpai/loghub) datasets)**:
  * **1.82 GB Uncompressed (`HDFS_v3 normal_trace.csv` / Browser)**: `\d{5,}` (101,536 hits) **9.82 sec** / `error|warn|fail|rpc` (1 hit) **17.34 sec**
  * **541 MB Compressed (`HDFS_v3_TraceBench.zip` / Browser `\d{5,}`)**: Full archive **138.83 sec** (21,573,386 hits) / `preprocessed/normal_trace.csv` path filter **35.79 sec** (101,536 hits; **~3.9x faster** than full archive, **~3.6x** decompression overhead vs. 9.82 sec uncompressed)
  * **1.56 GB Compressed (`Windows.tar.gz` / Browser)**: `Error` (506 hits / top 100 shown) **244.21 sec (~4m 04s)**
  * **26.09 GB Uncompressed (`Windows.log` / Windows GUI `hike-loggrep-prod.exe`)**: `Error` (506 hits / top 100 shown) **122.42 sec (~2m 02s)** — *~2.9x faster than compressed*
  * *Note: The difference between engine-only (5,563.6 MB/s) and real file reads (~218 MB/s) is due to storage I/O and browser decoding/UI overhead.*
  * *Note: To prevent browser memory exhaustion, **displayed rows are capped at the first 100 hits** (while total hit counts are tracked accurately).*

### Comparison with Other Tools (26 GB+ Log Investigation)
| Tool | Zero-Install (Single HTML/EXE) | GUI Preview | Shift_JIS Auto-Convert | 26 GB+ Stability & Memory |
| :--- | :---: | :---: | :---: | :--- |
| **Windows `findstr`** | ○ (Built-in) | × (CLI only) | △ | × (Very slow / prone to hang) |
| **GNU `grep` / `ripgrep`** | × (Install req.) | × (CLI only) | × | ◎ (Fastest CLI / Disk I/O bound) |
| **HikeLoggrep (Core)** | **◎** | **◎** | **◎** | **◎ (Fixed 12.2 MB WASM / ~2 min)** |

## Free vs. Paid (Pro / Audit) Comparison

| Feature | Free (Portable Core) | Paid (Pro / Audit: Planned, Not Yet Available) |
| :--- | :--- | :--- |
| **Search & View** | Fast grep, line boundaries, in-screen copy | Same + saved query re-run, diff comparison |
| **Export & Save** | `.log` / `.csv` / `.tsv` / `.jsonl` export (capped at top 100 displayed hits) | Evidence bundle export, context-aware extraction |
| **Redaction** | None | PII / IP / Token masking on export |
| **Tamper Detection** | None | Original filename / size / offset + SHA-256 signature |
| **Sharing** | Must share raw logs | Self-contained read-only HTML / JSONL archive |

## License & Commercial Use
* This repository (Core edition) is **Source-Available (Free for Personal & Internal Business Use)**, not OSI-approved Open Source (see [LICENSE](./LICENSE)).
* **Redistribution, resale, SaaS hosting, and external commercial/client deliverables are prohibited** (internal air-gapped execution within your own organization is permitted).
* For external commercial services, evidence bundling, masking, tamper detection, or read-only viewer export, please use the upcoming **Paid Edition (Pro / Audit)** (currently planned).

## Bug Reports & Contact
* Please submit bug reports or feature requests via GitHub Issues (see [CONTRIBUTING.md](./CONTRIBUTING.md)).

## Limitations & FAQ
* **Q. Why are displayed search results capped at the first 100 hits? (Is export also capped?)**
  * A. To prevent browser memory exhaustion (tab crashes) when tens of thousands or millions of lines match in multi-GB logs. The total hit count is tracked accurately, while **both display and export (`.log` / `.csv` / `.tsv` / `.jsonl`) are capped at the first 100 hits** (full-hit export is not supported). If you need to extract all matches, narrow down the regex or use CLI tools such as `ripgrep` / `GNU grep`.
* **Q. Can I use this in internal air-gapped environments or client sites?**
  * A. You may use it for **internal business operations and incident investigation within your own organization**. However, client deliverables, paid support services, and redistribution to third parties are prohibited without written permission or the Paid Edition.
* **Q. What happens with unsupported encodings (e.g., UTF-16 / EUC-JP)?**
  * A. Currently, only UTF-8 and Shift_JIS are supported. Other encodings may display garbled characters.
* **Q. Does it hang on very long lines, ReDoS regexes, or binary bytes?**
  * A. In CLI tests, a 5 MB single line (13.9 ms), `(a+)+b` ReDoS pattern (0.7 ms), mixed LF/CRLF, and NUL-byte lines all completed safely without crashing.

## Checksum Verification (SHA256SUMS.txt)
```powershell
# Windows (PowerShell)
Get-FileHash hike-loggrep-prod.exe, hike-loggrep-linux, hike-loggrep-portable.html -Algorithm SHA256
Get-Content SHA256SUMS.txt  # Verify that the hashes match
```
```bash
# Linux
sha256sum -c SHA256SUMS.txt
```

## Acknowledgments / Built with HIKE
* The core search engine and native GUI editions of this tool are built with the **HIKE** programming language. Special thanks to the HIKE project.
  * 👉 [kanryu/hike-lang](https://github.com/kanryu/hike-lang)
* Large-scale log benchmarks and verification were conducted using the **Loghub** dataset collection. Special thanks to the Loghub contributors.
  * 👉 [logpai/loghub](https://github.com/logpai/loghub)
