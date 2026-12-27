# Photo Crawler models

The AI models that Photo Crawler, a photo organizer for the Mac, downloads the first time it needs them. They run on
the user's own Mac.

The files are attached to this repository's [releases](../../releases), not committed to it. They were made by the
people credited below, not by Photo Crawler. Each is an exact copy of the file at its source: only the file name was
changed.

## models-v1

| File | Used for | Size | License |
|---|---|---|---|
| `clip-vit-b32-vision.onnx` | Comparing photos | 351,685,709 bytes | [MIT](licenses/clip-MIT.txt) |
| `nsfw-vit-int8.onnx` | Privacy check (NSFW or not) | 88,500,985 bytes | [Apache-2.0](licenses/nsfw-Apache-2.0.txt) |
| `orientation-v2.onnx` | Which way up a photo goes | 80,578,424 bytes | [MIT](licenses/orientation-MIT.txt) |
| `sface-2021dec.onnx` | Recognizing faces | 38,696,353 bytes | [Apache-2.0](licenses/sface-Apache-2.0.txt) |

To check downloaded files, put [SHA256SUMS](SHA256SUMS) beside them and run `shasum -a 256 -c SHA256SUMS`.

## Where they came from

### clip-vit-b32-vision.onnx

The image encoder of [CLIP ViT-B/32](https://github.com/openai/CLIP) by OpenAI, converted to ONNX by Xenova.
MIT, Copyright (c) 2021 OpenAI.

Source: [`onnx/vision_model.onnx`](https://huggingface.co/Xenova/clip-vit-base-patch32/blob/6b7c523703ae26e39be4b03774966f8571c7f523/onnx/vision_model.onnx)
in `Xenova/clip-vit-base-patch32`, revision `6b7c523`.

### nsfw-vit-int8.onnx

[vit-base-nsfw-detector](https://huggingface.co/AdamCodd/vit-base-nsfw-detector) by AdamCodd, fine-tuned from Google's
[vit-base-patch16-384](https://huggingface.co/google/vit-base-patch16-384); the quantized ONNX version. Apache-2.0, as
stated on its model card. The source has no license or notice file of its own, so the standard license text is included here.

Source: [`onnx/model_quantized.onnx`](https://huggingface.co/AdamCodd/vit-base-nsfw-detector/blob/8587de998f441aac03fdd57a85d2e4cb808c7d64/onnx/model_quantized.onnx)
in `AdamCodd/vit-base-nsfw-detector`, revision `8587de9`.

### orientation-v2.onnx

[Deep Image Orientation Detection](https://github.com/duartebarbosadev/deep-image-orientation-detection) v2 by Duarte
Barbosa. MIT, Copyright (c) 2025 Duarte Barbosa.

Source: [`orientation_model_v2_0.9882.onnx`](https://huggingface.co/DuarteBarbosa/deep-image-orientation-detection/blob/9bc7687b9fd5152e220084ca23e13e7fa1daec38/orientation_model_v2_0.9882.onnx)
in `DuarteBarbosa/deep-image-orientation-detection`, revision `9bc7687`.

### sface-2021dec.onnx

[SFace](https://github.com/zhongyy/SFace) by Yaoyao Zhong, converted to ONNX by Chengrui Wang and published in the
[OpenCV Zoo](https://github.com/opencv/opencv_zoo/tree/main/models/face_recognition_sface). Apache-2.0. The source
doesn't state what data it was trained on.

Source: [`face_recognition_sface_2021dec.onnx`](https://huggingface.co/opencv/face_recognition_sface/blob/3d7082438a6e4551e840c9b2bb60b71e8da4b524/face_recognition_sface_2021dec.onnx)
in `opencv/face_recognition_sface`, revision `3d70824`.

## Releases don't change

Photo Crawler accepts only files with exactly these sizes and hashes, so a published file is never replaced. A changed
model goes in a new release, under a new file name.
