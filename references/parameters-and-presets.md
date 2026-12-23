# AI Photo Retouching Parameters, Delivery Profiles & Preflight Reference

Objective thresholds for **natural portrait retouching, skin pore preservation, eyeglasses glare removal, teeth whitening, and corporate headshot color consistency**, aligned with [AI Photo Retouching](https://aiphotoretouching.com).

## 1. Core Specification Table

| Parameter | Target Value | Why It Matters |
| :--- | :---: | :--- |
| **Skin Texture Retention** | `Preserve micro-pores & fine hairs` | Eliminates 'wax figure' over-smoothing on 4K Retina displays |
| **Teeth & Sclera Brightness** | `+10% to +18% max luminance lift` | Avoids unnatural neon-white teeth or glowing eyes |
| **Web Color Space** | `sRGB IEC61966-2.1` | Prevents Display-P3 skin tones from turning dull in Chrome/LinkedIn |
| **Corporate Headshot Canvas** | `1600x2000 px (4:5) or 2000x2000 px (1:1)` | Survives LinkedIn, Slack, press kit, and badge crops cleanly |
| **Print / Studio Master** | `16-bit PNG or LZW TIFF @ 300 PPI` | Zero 8-bit gradient banding across studio backdrops |
| **EXIF Orientation** | `Normalized to 1 (Top-Left)` | Prevents sideways profile uploads across HR and CMS portals |

## 2. Delivery Profile Matrix

| Profile | Primary Target | Format / Structure | Key Constraint | Delivery Budget | Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **LinkedIn / Executive Headshot** | `2000x2000 px sRGB` | JPEG q94 (4:4:4) | Natural micro-pores | <= 1.5 MB | Subtle blemish cleanup, natural under-eye lift, zero plastic blur. |
| **Eyeglasses & Studio Glare Fix** | `Localized Lens Repair` | Lossless PNG -> sRGB | Symmetric catchlights | 200% zoom QA | Removes green/magenta AR coating glare while locking iris alignment. |
| **E-Commerce Fashion & Lookbook** | `2400x3000 px (4:5)` | 16-bit TIFF + WebP q90 | True fabric & skin tone | Consistent WB | Matches neutral skin undertones across multi-model SKU batches. |

## 3. Local Preflight Command

```bash
identify -format "File: %f | %wx%h px | Colorspace: %[colorspace] | ICC: %[profile:icc] | Orientation: %[orientation] | Quality: %Q\n" "$1"
```

## 4. Environment Notes
- Always keep raw inputs in a read-only `./raw/` folder and write outputs to `./dist/` so repeated runs stay idempotent.
- Cross-check final deliverables in the actual consumer environment (browser, mobile device, classroom projector, or notation editor).
