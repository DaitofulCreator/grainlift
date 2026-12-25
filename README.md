# Grainlift

[Open the photo upscaler](https://daitofulcreator.github.io/grainlift/)

Choose a photo, drop one onto the page or paste from the clipboard. Select 2× or 4×, inspect the result with the divider and save a PNG or JPEG.

## Design

- Local processing with no accounts, tracking or remote image services.
- Separable bicubic interpolation with adjustable edge contrast. This is a conventional resampler. It cannot reconstruct missing detail.
- PNG retains transparency. JPEG flattens onto white. Exports omit camera metadata.
- Output is limited to 64 megapixels and 16,384 pixels per edge. Browser memory constraints can lower these limits.

## Development

Open index.html directly or run `python -m http.server 8000`. No dependencies or build step.

To check an export, use a 640 × 480 source. The downloaded image should measure 1280 × 960 at 2× and 2560 × 1920 at 4×. Check transparency with a transparent PNG and try replacing the photo while processing.
