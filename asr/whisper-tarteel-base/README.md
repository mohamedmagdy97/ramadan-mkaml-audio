# Whisper base — Tarteel Quran fine-tune (int8 ONNX for sherpa-onnx)

Model: [tarteel-ai/whisper-base-ar-quran](https://huggingface.co/tarteel-ai/whisper-base-ar-quran),
Apache License 2.0 (fine-tuned from OpenAI Whisper base, MIT). Converted to the OpenAI checkpoint layout,
exported with sherpa-onnx's `scripts/whisper/export-onnx.py` (legacy TorchScript exporter) and quantized to int8.

Used by «سمّع لي» in «رمضان مكمّل», downloaded once on demand. Each file is split in 50 MiB pieces
(`<file>.p0`, `.p1`, …) because GitHub takes no file over 100 MB; the app joins them.

| file | bytes | sha256 |
|---|---|---|
| tarteel-base-encoder.int8.onnx | 29104814 | a3c9d4215ffc575fdb3d0ca093e454d1ee71fb00cdb584063dfba2514d7fa8f0 |
| tarteel-base-decoder.int8.onnx | 130659024 | 1b19292bee6eb2bd1514aa80793b580303b2868f8596ccf1bce79c46f3128c2b |
| tarteel-base-tokens.txt | 816730 | b34b360dbb493e781e479794586d661700670d65564001f23024971d1f2fa126 |

Check on 40 held-out ayat (tarteel-ai/everyayah test split, 3 reciters, diacritics stripped):
word error rate 13.3% (Whisper base: 48.4%).
