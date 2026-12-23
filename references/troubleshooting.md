# AI Photo Retouching Production Troubleshooting Matrix

Concrete failure modes observed during **natural portrait retouching, skin pore preservation, eyeglasses glare removal, teeth whitening, and corporate headshot color consistency**, with root causes and verified remedies.

| # | Observed Symptom | Root Cause | Verified Fix |
| :-: | :--- | :--- | :--- |
| 1 | **Plastic, airbrushed skin lacking natural pores** | Global Gaussian blur or excessive frequency-separation smoothing applied to the whole face | Target only temporary blemishes and harsh shine hotspots while leaving micro-pore texture and cheek fuzz intact. |
| 2 | **Glowing neon-white teeth and unnatural sclera** | Over-desaturating yellow tones and pushing exposure +40% on teeth | Cap luminance lift at +12–18% and keep subtle warm ivory highlights so smiles match ambient lighting. |
| 3 | **Asymmetrical pupils after eyeglasses glare cleanup** | Heavy whiteout specular reflection covering both iris and pupil | Inspect eyes at 200% magnification against a clean reference shot and verify symmetric catchlight direction. |
| 4 | **Orange or washed-out skin tones on LinkedIn/web** | Uploading raw iPhone Display-P3 or AdobeRGB without converting to sRGB | Convert explicitly to sRGB IEC61966-2.1 before saving web JPEGs. |
| 5 | **Color banding in smooth studio gray/blue backdrops** | Repeated 8-bit JPEG saves during multi-pass retouching | Run all retouching passes on lossless PNG/16-bit TIFF and compress to JPEG q94 only once at final export. |
| 6 | **Distorted jawline or warped background lines** | Aggressive face-slimming warp pulling straight door frames or collars inward | Keep geometric adjustments subtle (<= 5%) and inspect straight background edges at 100% zoom. |

## Escalation Checklist
1. Inspect the raw original before any conversion or compression pass.
2. Isolate a single representative sample (one portrait, one 8-item round, one phrase pair, or one score page) before running a full batch.
3. Cross-check against [AI Photo Retouching](https://aiphotoretouching.com/methodology) and re-verify in the destination viewer.
