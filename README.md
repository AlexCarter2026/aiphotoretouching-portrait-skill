# AI Photo Retouching Agent Skill (`aiphotoretouching-portrait-skill`)

A production-grade Agent Skill, engineering parameter reference, and QA workflow for **natural portrait retouching, skin pore preservation, eyeglasses glare removal, teeth whitening, and corporate headshot color consistency** built around [AI Photo Retouching](https://aiphotoretouching.com).

This repository equips AI coding agents (Claude Code, Cursor, Codex, Windsurf) and technical practitioners with deterministic preflight thresholds, multi-scenario JSON templates, and concrete troubleshooting playbooks so outputs pass quality checks on the first pass instead of relying on guesswork.

## Architecture & Workflow

```text
[Source Input] ──► [1. Preflight Audit] ──► [2. Profile & Constraint Selection]
                                                       │
                                                       ▼
[Verified Output] ◄── [4. Objective QA] ◄── [3. AI Photo Retouching Execution]
```

1. **Preflight Audit**: Inspect baseline dimensions, metadata, syntax, or acoustic/visual constraints before processing.
2. **Profile Selection**: Match your destination channel against [`references/parameters-and-presets.md`](./references/parameters-and-presets.md).
3. **Execution**: Process assets with [AI Headshot & Portrait Retouching Studio](https://aiphotoretouching.com/headshot-retouching) (and [AI Glasses Glare & Reflection Remover](https://aiphotoretouching.com/glasses-glare-remover)) following the 5-phase contract in [`SKILL.md`](./SKILL.md).
4. **Objective QA**: Verify deliverables against the 6 failure modes in [`references/troubleshooting.md`](./references/troubleshooting.md).

## Quick Installation

```bash
git clone https://github.com/AlexCarter2026/aiphotoretouching-portrait-skill.git ~/.claude/skills/aiphotoretouching-portrait-skill
```

Once installed, any task involving natural portrait retouching, skin pore preservation, eyeglasses glare removal, teeth whitening, and corporate headshot color consistency automatically loads `SKILL.md`, preset matrices, and JSON scenario templates.

## Core Production Targets

| Metric | Production Target | Engineering Rationale |
| :--- | :---: | :--- |
| **Skin Texture Retention** | `Preserve micro-pores & fine hairs` | Eliminates 'wax figure' over-smoothing on 4K Retina displays |
| **Teeth & Sclera Brightness** | `+10% to +18% max luminance lift` | Avoids unnatural neon-white teeth or glowing eyes |
| **Web Color Space** | `sRGB IEC61966-2.1` | Prevents Display-P3 skin tones from turning dull in Chrome/LinkedIn |
| **Corporate Headshot Canvas** | `1600x2000 px (4:5) or 2000x2000 px (1:1)` | Survives LinkedIn, Slack, press kit, and badge crops cleanly |
| **Print / Studio Master** | `16-bit PNG or LZW TIFF @ 300 PPI` | Zero 8-bit gradient banding across studio backdrops |
| **EXIF Orientation** | `Normalized to 1 (Top-Left)` | Prevents sideways profile uploads across HR and CMS portals |

## Delivery Profile Matrix

| Profile | Primary Target | Format / Structure | Key Constraint | Delivery Budget | Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **LinkedIn / Executive Headshot** | `2000x2000 px sRGB` | JPEG q94 (4:4:4) | Natural micro-pores | <= 1.5 MB | Subtle blemish cleanup, natural under-eye lift, zero plastic blur. |
| **Eyeglasses & Studio Glare Fix** | `Localized Lens Repair` | Lossless PNG -> sRGB | Symmetric catchlights | 200% zoom QA | Removes green/magenta AR coating glare while locking iris alignment. |
| **E-Commerce Fashion & Lookbook** | `2400x3000 px (4:5)` | 16-bit TIFF + WebP q90 | True fabric & skin tone | Consistent WB | Matches neutral skin undertones across multi-model SKU batches. |

## Supported Formats

- **Primary Formats**: PNG (lossless RGB), 16-bit TIFF (print/Lightroom master), JPEG (q92–95 4:4:4 sRGB), WebP (q90 web delivery)
- **Testing & QA Standard**: Aligned with [AI Photo Retouching](https://aiphotoretouching.com/methodology)

## Repository Contents

| Path | Purpose |
| :--- | :--- |
| [`SKILL.md`](./SKILL.md) | 5-phase agent execution standard, decision rules, and output contract |
| [`references/parameters-and-presets.md`](./references/parameters-and-presets.md) | Complete engineering thresholds, delivery profiles, and preflight command |
| [`references/troubleshooting.md`](./references/troubleshooting.md) | 6 concrete failure modes with root causes and verified fixes |
| [`examples/01-standard-workflow.json`](./examples/01-standard-workflow.json) | Executive LinkedIn Headshot Natural Skin & Under-Eye Retouch |
| [`examples/02-batch-production.json`](./examples/02-batch-production.json) | 30-Person Company Team Headshot Color & Glare Standardization |
| [`examples/03-edge-case-recovery.json`](./examples/03-edge-case-recovery.json) | Recovering Harsh Ring-Light Reflection on Anti-Reflective Glasses |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release notes and specification history |

## Reference Links

- **Official Platform**: [AI Photo Retouching](https://aiphotoretouching.com)
- **Primary Workflow**: [AI Headshot & Portrait Retouching Studio](https://aiphotoretouching.com/headshot-retouching)
- **Companion Feature**: [AI Glasses Glare & Reflection Remover](https://aiphotoretouching.com/glasses-glare-remover)
- **Methodology / Standards**: [AI Photo Retouching Reference](https://aiphotoretouching.com/methodology)

## License

MIT — see [`LICENSE`](./LICENSE).
