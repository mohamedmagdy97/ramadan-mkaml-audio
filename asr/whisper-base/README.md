# Whisper base (int8) for «سمّع لي»

OpenAI Whisper base (MIT licence), exported to ONNX int8 by k2-fsa/sherpa-onnx
(`sherpa-onnx-whisper-base`). Each file is split into 50 MiB pieces
(`<file>.p0`, `.p1`, …) because GitHub refuses files over 100 MB; the app
downloads the pieces in order and joins them, then checks the exact size.

| file | bytes | sha256 |
|---|---|---|
| base-encoder.int8.onnx | 29120534 | 0b8fb1304b6109976038efff5ace81720e00386f3ff6b54ee8c75291ca0a1e11 |
| base-decoder.int8.onnx | 130672026 | 9759d217388a01b3a4c7c15533201067b48ae819c4daafc8624e64b9409dc02d |
| base-tokens.txt | 816730 | b34b360dbb493e781e479794586d661700670d65564001f23024971d1f2fa126 |
