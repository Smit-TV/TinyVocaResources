---
license: apache-2.0
language:
- fr
pipeline_tag: text-to-speech
tags:
- text-to-speech
- french
- g2p
- onnx
- gguf
- tiny-voca
---
# tiny-voca-french (v2 + neural FrenchG2P, zero eSpeak)

A small French text-to-speech model with five voices, built on
[tiny-voca](https://github.com/n4ze3m/tiny-voca).

- **Acoustic model (v2, `pulse_vocos`)**: **2.53M parameters**, 5 voices (`F1`, `M1`, `GF2`, `NM`, `SW`), trained from scratch on 55.6 hours of French speech (`24 kHz` mono).
- **Neural French G2P (`FrenchG2P` v2, zero `espeak-ng`)**: **1.25M parameters** (`1.37 MB` in `Q8_0`, or ultra-compact `903k` / `1.00 MB` variant), sentence-level non-autoregressive CTC (`ConvNeXt + RoPE` Stack, `125` joint phone/stress/punct/`<sp>` classes) + deterministic Micro-TN v4.
  - **Surpasses eSpeak NG 1.51 + rules v4 (`267/272`)**: achieves **`270/272 (99.26%, PER 0.10%)`** on the adversarial E01 French benchmark (`9/10` categories at `100%`), **`PER 0.049%`** (`exact_full 98.42%`, `stress 99.98%`, `punct 100.0%`) on 4,996 unseen natural French sentences, and **`98.89%`** on the 3,868-word independent CNRS `Lexique383` + Wiktionary `ipa-dict` consensus.
- **All-in-one single-file pure JS**: **`gguf/tiny-voca-french-g2p-q8_0.gguf` (`7.47 MB`)** packs both the 5-voice acoustic model and the neural French G2P into a single Apache-2.0 GGUF file running at **~20–24× real time** in pure JavaScript (`21 ms` cold start, zero `espeak-ng`, zero GPL, zero Pyodide, zero ONNX Runtime Web, zero WASM).

<audio controls src="https://huggingface.co/ymelka/tiny-voca-french/resolve/main/samples/F1-2.wav"></audio>

- Live pure-JS browser demo (`7.47 MB` total, zero eSpeak/WASM): https://huggingface.co/spaces/ymelka/tiny-voca-french
- Code: https://github.com/yoch/tiny-voca (`french` branch)
- Previous release (`v1`, 4.53M cepstral, step 90,351): available under Hugging Face revision [`v1`](https://huggingface.co/ymelka/tiny-voca-french/tree/v1)

| | |
|---|---|
| Acoustic parameters | 2,530,726 (`pulse_vocos`, `synth_fft=512`, `synth_hop=128`, `vocos_band=[8, 42]`) |
| Neural G2P parameters | 1,249,789 (`g2p_4blk_wide_v2`, recommended) or 903,357 (`g2p_4blk_v2`, compact) |
| Voices | `F1`, `M1`, `GF2`, `NM` (female, male, female, male), `SW` (female) |
| Output | 24 kHz mono |
| Runtime dependencies | **None** in pure JS (`7.47 MB` single GGUF); **no `espeak-ng`** in Python with `--g2p` |
| License | Apache-2.0 (acoustic + G2P + JS runtime) |

## Voices

| Voice | Gender | Source of the training audio |
|---|---|---|
| `F1` | female | Qwen3-TTS, a voice designed from a text description |
| `M1` | male | Qwen3-TTS, a voice designed from a text description |
| `GF2` | female | Gemini TTS, a designed voice |
| `NM` | male | Gemini TTS, a designed voice |
| `SW` | female | The SIWIS French Speech Synthesis Database: studio recordings of a real speaker |

`F1`, `M1`, `GF2`, and `NM` are synthetic voices: they do not imitate any real person. `SW` is learnt from recordings of one real speaker, published under CC BY 4.0 (see [License and attribution](#license-and-attribution)).

## Samples

| Text | F1 | M1 | GF2 | NM | SW |
|---|---|---|---|---|---|
| Me promets-tu de m'appeler dès ton arrivée à Marseille ? | <audio controls src="https://huggingface.co/ymelka/tiny-voca-french/resolve/main/samples/F1-1.wav"></audio> | <audio controls src="https://huggingface.co/ymelka/tiny-voca-french/resolve/main/samples/M1-1.wav"></audio> | <audio controls src="https://huggingface.co/ymelka/tiny-voca-french/resolve/main/samples/GF2-1.wav"></audio> | <audio controls src="https://huggingface.co/ymelka/tiny-voca-french/resolve/main/samples/NM-1.wav"></audio> | <audio controls src="https://huggingface.co/ymelka/tiny-voca-french/resolve/main/samples/SW-1.wav"></audio> |
| Je n'arrive pas à croire qu'il soit déjà neuf heures et demie ; nous devrions partir maintenant ! | <audio controls src="https://huggingface.co/ymelka/tiny-voca-french/resolve/main/samples/F1-2.wav"></audio> | <audio controls src="https://huggingface.co/ymelka/tiny-voca-french/resolve/main/samples/M1-2.wav"></audio> | <audio controls src="https://huggingface.co/ymelka/tiny-voca-french/resolve/main/samples/GF2-2.wav"></audio> | <audio controls src="https://huggingface.co/ymelka/tiny-voca-french/resolve/main/samples/NM-2.wav"></audio> | <audio controls src="https://huggingface.co/ymelka/tiny-voca-french/resolve/main/samples/SW-2.wav"></audio> |

## Files

### All-in-one Pure-JS GGUF (Acoustic V2-F + Neural FrenchG2P, zero eSpeak)

| File | Size | Contents |
|---|---:|---|
| **`gguf/tiny-voca-french-g2p-q8_0.gguf`** | **7.47 MB** | **Recommended**: V2-F 5-voice acoustic + `g2p_4blk_wide_v2` (`1.25M`, E01 `270/272 = 99.26%`), GGML `Q8_0` |
| `gguf/tiny-voca-french-g2p-compact-q8_0.gguf` | 7.09 MB | Ultra-compact: V2-F 5-voice acoustic + `g2p_4blk_v2` (`903k`, `1.00 MB` G2P, E01 `266/272 = 97.79%`), GGML `Q8_0` |

### Standalone Neural FrenchG2P (`g2p/`)

| File | Size | Contents |
|---|---:|---|
| `g2p/g2p_4blk_wide_v2_best.pt` | 5.02 MB | PyTorch checkpoint (`C=192, FF=512`, `1.25M` params) |
| `g2p/g2p_4blk_wide_v2_fp32.onnx` | 5.06 MB | ONNX FP32 (`0/272` E01 diffs vs PyTorch) |
| `g2p/g2p_4blk_wide_v2_int8.onnx` | 1.54 MB | Dynamic per-channel INT8 ONNX (`0/272` E01 diffs vs PyTorch) |
| `g2p/g2p_4blk_wide_v2_q8_0.gguf` | 1.37 MB | Standalone GGUF v3 `Q8_0` (`0/272` E01 diffs vs PyTorch) |
| `g2p/g2p_4blk_v2_best.pt` | 3.63 MB | Ultra-compact PyTorch checkpoint (`C=160, FF=448`, `903k` params) |
| `g2p/g2p_4blk_v2_fp32.onnx` | 3.67 MB | Ultra-compact ONNX FP32 (`0/272` E01 diffs) |
| `g2p/g2p_4blk_v2_int8.onnx` | 1.17 MB | Ultra-compact INT8 ONNX (`0/272` E01 diffs) |
| `g2p/g2p_4blk_v2_q8_0.gguf` | 1.00 MB | Ultra-compact standalone GGUF v3 `Q8_0` (`0/272` E01, `0/500` val diffs) |

### Acoustic-only V2-F weights

| File | Size | Contents |
|---|---:|---|
| `tiny-voca-french.pt` | 10.18 MB | PyTorch weights, float32 (step 115,000) |
| `onnx/model.onnx` | 12.72 MB | Optimized ONNX graph, FP32, opset 17 |
| `onnx/model_int8.onnx` | 5.83 MB | Dynamic INT8 (per-channel trunk; heads & DSP kept FP32) |
| `gguf/tiny-voca-french-f32.gguf` | 10.14 MB | Pure JS GGUF v3, float32 (acoustic only) |
| `gguf/tiny-voca-french-q8_0.gguf` | 6.09 MB | Pure JS GGUF v3, GGML Q8_0 (acoustic only) |
| `config.json` | 3.9 KB | Model settings, phoneme vocabulary, voices |

SHA-256 (new V2 neural G2P + merged GGUFs):
- `gguf/tiny-voca-french-g2p-q8_0.gguf`: `2d0ff9fea5f868e358447112b7d92cc2858a23e4542a14c46addcdc3ceed951a`
- `gguf/tiny-voca-french-g2p-compact-q8_0.gguf`: `86d2389bfa0abefe90f138731a72938c3e5d28943ef79536e1898cb905e7c939`
- `g2p/g2p_4blk_wide_v2_best.pt`: `2ba5b3a0ad5fb110b6a89a96d788f6f34b3ff6d6aeade8edaaa1031237c95f81`
- `g2p/g2p_4blk_wide_v2_int8.onnx`: `5e86c74ddd8662a197b48bd001473f81f06eadc99702309dead277c6400b9ef3`
- `g2p/g2p_4blk_v2_best.pt`: `427863f583ff55762e7a9f871ea7124af6ad2ae3c2b64007bfe21e2be979f03b`
- `g2p/g2p_4blk_v2_int8.onnx`: `986e8e4785309b93057d928a78679f88324e7fa139103de79d0f5a6f5efc083b`

## Usage (Zero eSpeak NG)

### Pure JavaScript / Node.js (single 7.47 MB GGUF, zero dependencies)

```bash
node js/say_fr.mjs "Bonjour ! Les poules du couvent couvent à 18h30." \
  --file tiny-voca-french/gguf/tiny-voca-french-g2p-q8_0.gguf \
  --voice F1 --output bonjour.wav
```

### Python (PyTorch or ONNX, zero eSpeak NG)

```bash
pip install "tiny-voca @ git+https://github.com/yoch/tiny-voca@french"
hf download ymelka/tiny-voca-french --local-dir tiny-voca-french

python -m tiny_voca.infer \
  --checkpoint tiny-voca-french/tiny-voca-french.pt \
  --g2p tiny-voca-french/g2p/g2p_4blk_wide_v2_int8.onnx \
  --voice F1 \
  --text "Bonjour ! Rendez-vous le 14/07/2026 à 18h30 pour 12,50 €." \
  --output bonjour.wav
```

## Benchmarks

### Neural FrenchG2P v2

| Model | G2P Size (`Q8_0` / merged) | Natural Val `PER` (4,996) | Val `exact_full` | E01 (272) | `Lexique383 + ipa-dict` (3,868) | JS G2P latency |
|---|---:|---:|---:|---:|---:|---:|
| **`g2p_4blk_wide_v2`** (`1.25M`) | **`1.37 MB` / `7.47 MB`** | **`0.049 %`** | **`98.42 %`** | **`270/272 (99.26 %, PER 0.10 %)`** | **`98.89 %`** | `11.9 ms`/sent |
| `g2p_4blk_v2` (`903k`) | `1.00 MB` / `7.09 MB` | `0.054 %` | `98.24 %` | `266/272 (97.79 %, PER 0.42 %)` | `98.84 %` | `9.0 ms`/sent |

### Acoustic Model (v2 vs v1)

Measured on Apple Silicon CPU across all 5 voices:

| Metric | v1 (`4.53M`, cepstral) | **v2 (`2.53M`, `pulse_vocos`)** |
|---|---:|---:|
| Deep `M1` (20 utterances, 70–105 Hz) mel / STFT | `0.4667` / `1.2721` | **`0.4552` / `1.1911`** |
| Deep `M1` phrase-final 250 ms noise/harmonic | `-9.2 dB` | **`-19.2 dB`** (`10 dB` cleaner) |
| Held-out 200-utterance reserve clipping (`peak > 1.0`) | `5 / 200` | **`0 / 200`** |
| Held-out 200-utterance duration rel. error | `7.39 %` | **`6.19 %`** |
| ONNX FP32 / INT8 speed (1t / 4t CPU) | `120–137×` / `233–260×` | **`262–271×` / `405–475×`** |
| Pure JS single-GGUF end-to-end (G2P + V2-F) | — | **`20–24× RT` (`21 ms` cold start)** |

## License and attribution

Apache-2.0 for the code and the weights (acoustic model + neural FrenchG2P + pure-JS runtime).

The `SW` voice is learnt from the SIWIS French Speech Synthesis Database (CC BY 4.0):

> Pierre-Edouard Honnet, Alexandros Lazaridis, Philip N. Garner and Junichi Yamagishi.
> The SIWIS French Speech Synthesis Database – Design and recording of a high quality French database for speech synthesis.
> Idiap-Internal-RR-06-2017. https://doi.org/10.7488/ds/1705

## Citation

```bibtex
@software{nazeem2026tinyvoca,
  author = {Nazeem, Muhammed},
  title  = {tiny-voca: a 4.5M-parameter two-voice English text-to-speech model},
  year   = {2026},
  url    = {https://huggingface.co/n4ze3m/tiny-voca}
}
```
