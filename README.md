# MoreMoreTools Public Test Samples

Non-personal, reproducible test fixtures for verifying client-side browser file tools at **[moremoretools.com](https://moremoretools.com/)**:

- **200KB PDF compression benchmarks** (unchanged pass-through, passing compression with text-layer trade-off, and an honest over-limit failure)
- **JPEG XL (`.jxl`) sample image** for testing WebAssembly `libjxl` decoding and PNG/JPG/WebP export
- **JSON Canvas 1.0 (`.canvas`) sample board** for testing Obsidian Canvas rendering and PNG/SVG export

---

## 1. 200KB PDF Test Suite (`pdf-200kb/`)

Used on the live verification page: **[Compress PDF to 200KB — Real Test Examples](https://moremoretools.com/compress-pdf-to-200kb/#examples)** (and the main **[PDF Compressor](https://moremoretools.com/compress-pdf/)**).

All three inputs are synthetic PDFs containing zero personal data and a searchable marker line (`Sample line 024`). Target setting: `200KB` (`204,800` bytes binary). Reference outputs were recorded in Chrome 158 on December 6, 2026:

| File | Role | Exact size | SHA-256 (first 16) | Fits 204,800 B? | Text searchable? |
| --- | --- | ---: | --- | --- | --- |
| `pdf-200kb/note.pdf` | Short text note (input = output) | 1,057 bytes | `0b188ce42a052b85` | Yes (returned untouched) | Yes |
| `pdf-200kb/mixed.pdf` | Mixed text + texture input | 409,243 bytes | `7fa56f59099be7ea` | Input | Yes |
| `pdf-200kb/mixed-result.pdf` | Compressed output of `mixed.pdf` | 199,053 bytes | `7b9b805b11ffd49f` | Yes (-51.4%) | No (rasterized) |
| `pdf-200kb/packet.pdf` | 180-page packet input | 478,481 bytes | `562c407cc10e2a8b` | Input | Yes |
| `pdf-200kb/packet-result.pdf` | Output of `packet.pdf` | 449,010 bytes | `ec8cf5e53d5271f1` | **No (still over limit)** | No (rasterized) |

### Fine-print before/after crop (`mixed.pdf` → `mixed-result.pdf`)

| Original (selectable vector text) | Output (re-encoded page image) |
| --- | --- |
| ![Original detail](pdf-200kb/before.png) | ![Output detail](pdf-200kb/after.png) |

### How to reproduce locally
1. Open [moremoretools.com/compress-pdf-to-200kb/](https://moremoretools.com/compress-pdf-to-200kb/) in any modern browser.
2. Drop `pdf-200kb/note.pdf`, `pdf-200kb/mixed.pdf`, or `pdf-200kb/packet.pdf` (you can watch DevTools → Network tab to confirm zero bytes are uploaded).
3. Compare the output byte count and try searching for `Sample line 024` in your PDF reader.

---

## 2. JPEG XL Sample (`jxl/`)

| File | Dimensions | Exact size | SHA-256 (first 16) | Notes |
| --- | --- | ---: | --- | --- |
| `jxl/sample.jxl` | 640 × 360 | 32,335 bytes | `f2e43970077cf64c` | Lossy JPEG XL reference photograph |

Test decoding and lossless PNG vs. JPG/WebP export locally in the **[JXL Viewer](https://moremoretools.com/jxl-viewer/)**, or read our measured format breakdown in **[What Is a JXL File?](https://moremoretools.com/blog/what-is-a-jxl-file/)**.

---

## 3. JSON Canvas 1.0 Sample (`json-canvas/`)

| File | Exact size | SHA-256 (first 16) | Notes |
| --- | ---: | --- | --- |
| `json-canvas/sample.canvas` | 763 bytes | `929d41fab735fc53` | Minimal valid JSON Canvas 1.0 board (text cards, group, colors, edges) |

Open and export this board to 1×/2× PNG or editable SVG locally in the **[JSON Canvas Viewer](https://moremoretools.com/json-canvas-viewer/)**, or see the **[JSON Canvas 1.0 schema & repair guide](https://moremoretools.com/blog/what-is-a-json-canvas-file/)**.

> **Standalone SVG CLI & Library:** Looking for a zero-dependency Node/TypeScript renderer for `.canvas` files? See **[nextCY/jsoncanvas-to-svg](https://github.com/nextCY/jsoncanvas-to-svg)**.

---

## 4. Carpentry Layout Reference Cases (Imperial & Metric)

Deterministic reference inputs for verifying zero-drift cumulative `0`-origin tape marks and cut lists across our three browser layout calculators (available in 11 languages including English, [简体中文](https://moremoretools.com/zh/), [繁體中文](https://moremoretools.com/zh-tw/), [日本語](https://moremoretools.com/ja/), [한국어](https://moremoretools.com/ko/), [Deutsch](https://moremoretools.com/de/), [Français](https://moremoretools.com/fr/), [Español](https://moremoretools.com/es/), and [Português](https://moremoretools.com/pt/)):

| Calculator | Worked Imperial Case | Worked Metric Case | Expected Output |
| --- | --- | --- | --- |
| **[Board & Batten Calculator](https://moremoretools.com/board-and-batten-calculator/)** | `144 in` wall, `3 1/2 in` battens, `8` battens | `3600 mm` wall, `90 mm` battens, `8` battens | `16 9/16″` (`411.4 mm`) clear gap across 7 openings |
| **[Wainscoting & Picture Frame Calculator](https://moremoretools.com/wainscoting-calculator/)** | `144 × 36 in` wall, `3 1/2 in` stiles, `5 1/2 in` bottom rail, `4` panels | `3600 × 900 mm` wall, `90 mm` stiles, `140 mm` bottom rail, `4` panels | `31 5/8 × 27″` (`787.5 × 670 mm`) panel openings + cut list |
| **[Stair Stringer Calculator](https://moremoretools.com/stair-stringer-calculator/)** | `54 in` rise, `10 1/2 in` run, `1 1/2 in` tread, `7 3/4 in` max riser | `1350 mm` rise, `270 mm` run, `40 mm` tread, `195 mm` max riser | `7` risers @ `7 11/16″` (`192.9 mm`), bottom cut `6 3/16″` (`152.9 mm`) |

---

## License

- Synthetic PDF fixtures (`pdf-200kb/*`), `json-canvas/sample.canvas`, and documentation are released under the **MIT License** (see `LICENSE`).
- `jxl/sample.jxl` is encoded from a public Unsplash photograph (Unsplash License, via Lorem Picsum).
