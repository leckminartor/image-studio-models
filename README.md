# Image Studio upscale models

ONNX versions of four community 4x upscale models for the Image Studio app.
The app downloads these files on demand and checks the SHA-256 hash.

All models make an image 4x bigger. They are the work of their authors.
The `.onnx` files were converted from the authors' `.pth` files with PyTorch
and spandrel. Only the file format changed. Nothing was retrained.

| File | Model | Author | Licence | SHA-256 |
| --- | --- | --- | --- | --- |
| `4x-ultrasharp.onnx` | 4x-UltraSharp | Kim2091 | CC BY-NC-SA 4.0 | `8659d6fb7d2dfb2475d2c28398aaa6667065f9be5ce17d69694a2d2027974c51` |
| `4x-nmkd-superscale.onnx` | 4x_NMKD-Superscale-SP_178000_G | NMKD | WTFPL | `e7008aec450f37dd0d2e20165bf176fa74d5b9e09030f90ae6fc88522b9c4be5` |
| `4x-nomos8ksc.onnx` | 4xNomos8kSC | Philip Hofmann (Phhofm) | CC BY 4.0 | `cde7af0a524007bbbd096633b112d1e7ccff43d85930f3b4d1196a10e23482b2` |
| `4x-uniscale-balanced.onnx` | 4x-UniScale-Balanced [72000g] | Kim2091 | CC BY-NC-SA 4.0 | `4f6a7eabe4dfa3e6dbbb1aaed318d9579083dcdf47aa37c40bad6844a733c0e3` |

## Licence notes

- **4x-UltraSharp** and **UniScale Balanced** (Kim2091): CC BY-NC-SA 4.0.
  The ONNX versions are shared under the same licence. Credit the author.
  The models may not be used commercially. Sources:
  https://openmodeldb.info/models/4x-UltraSharp and
  https://openmodeldb.info/models/4x-UniScale-Balanced. Full text:
  `LICENSE-CC-BY-NC-SA-4.0.txt`.
- **NMKD Superscale** (NMKD): OpenModelDB lists it as WTFPL
  (https://openmodeldb.info/models/4x-NMKD-Superscale). Some repost sites
  give CC BY-NC-SA instead, so credit NMKD and do not sell the model.
  Full text: `LICENSE-WTFPL.txt`.
- **Nomos8kSC** (Philip Hofmann / Phhofm): CC BY 4.0. Credit the author.
  Source: https://github.com/Phhofm/models/tree/main/4xNomos8kSC. Full text:
  `LICENSE-CC-BY-4.0.txt`.

The licence of a model does not cover the images made with it. The licence of
an upscaled image depends on the original image.

## Download

https://github.com/leckminartor/image-studio-models/releases/download/models-v1/4x-ultrasharp.onnx

Replace the file name for the other models. The files are about 64 MB each.

These files come with no warranty. They are provided as is.
