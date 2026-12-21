WEB AR Deployment:

Constrains:
1. File exchange is limited with CDJ for 20 MB Files.
2. Scalling 3D Objects.


Qustions:
Does  image processing from AR. org scales it to various radios?




## Mobile AR asset optimization

The live page references local regional assets and loads models only when a
printed image is recognized. Original GLBs and tracking files are retained as
runtime fallbacks. Shared character models are hosted by the Galápagos region.

- Original model payload: 44.05 MB.
- Optimized unique model and texture payload: 9.58 MB (78.3% reduction).
- Original tracking file: 7.50 MB.
- Losslessly compressed tracking file: 3.67 MB.
- Khronos glTF Validator: zero errors in 11 original and optimized pairs.

The models were already Draco-compressed. Optimized variants retain the source
geometry bytes and share content-addressed external textures. Opaque base-color
textures use full-resolution, high-quality JPEG only when the measured PSNR
is at least 42 dB and file size falls. Other textures retain their original PNG.
No source file contains an embedded animation clip.

Browser fallback, model-cache eviction and retries were tested with synthetic
events. Physical-book acceptance testing and representative iOS/Android
performance measurements remain necessary before production deployment.

Per-model sizes and texture measurements are in
[asset-report.json](optimized-v1/asset-report.json).

A local headless Chrome run with a synthetic camera frame from the compiled
tracking data successfully recognized target 3 (penguin1) and rendered its
optimized model. Observed tracking readiness was 1.69 s and
recognition-to-model display was 1.38 s. These desktop measurements
were collected locally and are not representative mobile benchmarks.
