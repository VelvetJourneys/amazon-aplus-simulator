# Amazon A+ Content Mobile Simulator & Spec Linter (`v1.0.0`)
![Amazon A+ Content Mobile Simulator & Spec Linter](assets/og-preview-1200x630.jpg)
**Live Tool:** [https://velvetjourneys.github.io/amazon-aplus-simulator/](https://velvetjourneys.github.io/amazon-aplus-simulator/)  
**1-Click Demo:** [https://velvetjourneys.github.io/amazon-aplus-simulator/?demo=aplus](https://velvetjourneys.github.io/amazon-aplus-simulator/?demo=aplus)

A free, zero-dependency, **100% browser-local** simulator and pre-flight linter for **Amazon KDP A+ Content** and **Brand Registry EBC / Premium A+** modules. Preview exactly how your `970×600`, `970×300`, `300×300`, `600×180`, and `1464×600` banners scale down on an iPhone (`375px`) before uploading to Amazon.

Zero file uploads. Zero telemetry. Works offline via `file://`.

---

## What It Checks

- **Mobile (`375px`) vs. Desktop (`970px` / `1464px`) Live Preview:** See real `0.35×` downscaling on mobile (where 70%+ of Amazon shoppers browse), plus a Side-by-Side mode and Mobile Glance Test.
- **Exact Pixel & Aspect Ratio Spec Audit:** Auto-detects official Standard A+ (`970×600`, `970×300`, `300×300`, `600×180`, `300×400`, `150×300`) and Premium A+ (`1464×600`, `600×450`) module slots.
- **Binary CMYK JPEG Detection:** Parses raw JPEG `SOF0/SOF2` markers in `Uint8Array` to catch CMYK files before Amazon rejects or color-shifts them.
- **File Format & Weight Audit:** Flags unsupported formats (`WebP`, `GIF`, `SVG`, `PDF`) and warns when files exceed Amazon's `2 MB` limit or slow-loading mobile thresholds.
- **100-Character Image Alt-Text Compliance Linter:** Real-time character cap check + Amazon moderation trigger detection (pricing, `$`, `free`, `bestseller`, `#1`, `guaranteed`, `award-winning`, time-sensitive claims, `amazon`/`kindle` brand words, URLs, and keyword stuffing).
- **1-Click Exports:** Copy a clean KDP / Seller Central upload manifest (module order + verified alt-text) or download a high-res `2×` Mobile Preview Proof PNG for client/team approval.
- **Duplicate Filename Guard:** Flags repeated filenames so identical names don't get confused in Seller Central's upload manifest.

**Keyboard shortcuts:** `1` Mobile · `2` Desktop · `3` Side-by-Side · `B` Glance Blur · `T` Theme.

---

## Sister Open-Source Tool

Preparing a print book or EPUB 3? Check cover geometry, TrimBox, embedded fonts, EU EAA accessibility, and W3C TDMRep locally:  
**[KDP Pre-Flight Inspector](https://velvetjourneys.github.io/kdp-preflight-inspector/)**

---

## Need Custom Bookstore-Grade A+ Modules?

Built by **Velvet Studio** (Abduraman Umerov):
- **Live A+ & Book Showcase:** [https://destinations.velvetjourneys.online/work-with-me/](https://destinations.velvetjourneys.online/work-with-me/)
- **Book a 48h Pilot ($150–$250):** [https://contra.com/abduraman_umerov/services?r=abduraman_umerov](https://contra.com/abduraman_umerov/services?r=abduraman_umerov)
- **3-Page Studio Dossier (PDF):** [https://destinations.velvetjourneys.online/assets/docs/Velvet-Studio-Dossier-2026.pdf](https://destinations.velvetjourneys.online/assets/docs/Velvet-Studio-Dossier-2026.pdf)

---

## License

MIT License — see [LICENSE](LICENSE).
