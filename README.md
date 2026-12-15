# astro-models

Model files that Astro Cut downloads for on-device captions. Each model lives in a release, with its licence, its credit and a SHA256SUMS file. Astro checks every file against its sha256 before using it.

## IndicConformer Tamil

Release: `indicconformer-ta-v1`

- Model: IndicConformer Tamil (`indicconformer_stt_ta_hybrid_rnnt_large`), made by AI4Bharat, Indian Institute of Technology Madras: https://github.com/AI4Bharat/IndicConformerASR
- Official checkpoint: https://huggingface.co/ai4bharat/indicconformer_stt_ta_hybrid_ctc_rnnt_large (revision 8c31aa8d04964b8fc87e4eaaee7916f7d2c024da)
- Licence: MIT, as AI4Bharat publishes it (`LICENSE`).
- Built with NVIDIA NeMo (Apache-2.0): https://github.com/NVIDIA/NeMo
- These files are an ONNX export of that checkpoint (encoder, decoder, joiner, 8-bit encoder matrix products) made by Astro Cut. The weights are AI4Bharat's; only the file format and numeric precision changed.

| File | sha256 |
|---|---|
| encoder.int8.onnx | 7ffc810e1d99d3c957317b62b3b4c7f6955df25faf902e502ed14c54565dbf87 |
| decoder.int8.onnx | e1f78fd6aed6e111d25afd2e60916214f2964664e81927ebc83a87b92e5c538a |
| joiner.int8.onnx | 718dab6dbca524ced743a05007dd6367e5229afb97bf4ec310ed3819d9de0f04 |
| tokens.txt | 61c6ad5e1d4b28ebbd38853209cf169bdc4dcd62cc32d9ec5185f3530371636d |
