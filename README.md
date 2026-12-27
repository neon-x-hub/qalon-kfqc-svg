# King Fahd Complex Mushaf — Qalun 'an Nafi' — Optimized SVG Pages

Independently accessible, size-optimized SVG pages derived from [quran-ws/quran-svg](https://github.com/quran-ws/quran-svg) (`mushafs/qalon/kfqc/svg`), served via GitHub Pages.

## Overview

This repository distributes an SVGO-optimized version of **King Fahd Complex Mushaf — Qalun 'an Nafi'** (`مصحف المدينة المنورة (قالون عن نافع)`), with each of the 604 Mushaf pages available as an individual vector SVG file over HTTPS.

- **Original size:** 293.60 MB
- **Optimized size:** 103.39 MB (**64.78%** reduction)
- **Upstream source revision:** `ad3dfc17a2853635e3ed566ebce9f6d3cad8d478`

## Visual Showcase & Closeness Benchmark

![Visual comparison of original vs optimized Mushaf page](./assets/showcase.png)

Automated pixel-level benchmark rendered via `resvg` at `690px` width comparing the optimized SVGs against the upstream originals:

| Metric | Value |
|---|---|
| Pages benchmarked | 60 / 604 |
| Raw repository size | 293.60 MB → 103.39 MB (**-64.78%**) |
| Gzip-9 wire size (60 pages) | 9.39 MB → 3.21 MB (**-65.83%**) |
| Mean SSIM (visual similarity) | **0.98691** |
| Minimum SSIM (worst page) | 0.9826 (page 492) |
| Mean PSNR | 28.09 dB |
| Mean Foreground Ink IoU | 93.2% |
| Mean Pixel Agreement (≤ 12/255) | 93.21% |

## Source and Attribution

- **Original project:** [quran-ws/quran-svg](https://github.com/quran-ws/quran-svg)
- **Original maintainers:** [Quran.ws](https://github.com/quran-ws)
- **Distribution maintainer:** [neon-x-hub](https://github.com/neon-x-hub)

This is an independently maintained derivative distribution. It is not an official release of Quran.ws and is not affiliated with or endorsed by its maintainers.

### Licensing

1. **Quran.ws contributions:** Licensed under Creative Commons Attribution 4.0 International (CC BY 4.0).
2. **Mushaf artwork:** Belongs to the King Fahd Glorious Qur'an Printing Complex (KFQC) under its published usage terms.

See [LICENSE](./LICENSE) and [NOTICE.md](./NOTICE.md) for full upstream terms.

## Optimization Configuration

| Setting | Value |
|---|---|
| Optimizer | SVGO |
| Multipass | Enabled |
| Float precision | `1` (with `transformPrecision: 5`, `cleanupNumericValues` `4`) |
| Preset | `preset-default` (`removeViewBox: false`, `curveSmoothShorthands: false`) |
| Output format | Vector SVG (no rasterization) |

## Accessing Individual Pages

**Primary (GitHub Pages CDN):**

```text
https://neon-x-hub.github.io/qalon-kfqc-svg/pages/001.svg
```

**Fallback (Raw GitHub):**

```text
https://raw.githubusercontent.com/neon-x-hub/qalon-kfqc-svg/main/pages/001.svg
```

Machine-readable page metadata, sizes, benchmark summary, and SHA-256 checksums are published in [manifest.json](./manifest.json).

## Accuracy and Verification

The Qur'an must be handled with the utmost care. Any discovered rendering discrepancies should be reported before production use, and text/artwork corrections upstream can be sent to `corrections@quran.ws`.
