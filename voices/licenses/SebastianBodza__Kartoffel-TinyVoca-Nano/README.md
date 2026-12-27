---
library_name: pytorch
language:
- de
license: cc-by-4.0
pipeline_tag: text-to-speech
tags:
- text-to-speech
- tts
- german
- kartoffel
- tinyvoca
- speech-generation
- cpu-tts
- fast-tts
- onnx
- nsf-istftnet
- wavlm
- emotion
widget:
- src: examples/m10_male_deep.wav
  example_title: m10 (Deep Male · Tech)
- src: examples/f01_female_clear.wav
  example_title: f01 (Clear Female · Tech)
- src: examples/s01_news_anchor.wav
  example_title: s01 (News Anchor)
---

# 🥔⚡ Kartoffel-TinyVoca-Nano · v0.3.3
### Ultra-Tiny German TTS with Emotions (6.8M Params · 74 Voices · ~15× Realtime on 1 CPU Thread)

<img src="https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Nano/resolve/main/kartoffel.webp" alt="Kartoffel-TinyVoca Drillinge" width="520" />

<div style="display: flex; align-items: center; gap: 12px; margin: 12px 0;">
  <a href="https://huggingface.co/spaces/SebastianBodza/Kartoffel-TinyVoca">
    <img src="https://huggingface.co/datasets/huggingface/badges/resolve/main/open-in-hf-spaces-sm.svg" alt="Open in HF Spaces" />
  </a>
</div>

**v0.3.3** adds emotion control to v0.3.1: **neutral, angry, happy, sad**, with adjustable strength. Same architecture and size, retrained vocoder, and existing code keeps working.

### 🎭 What's New in `v0.3.3`

```python
wav = tts.synthesize("Das kann doch nicht wahr sein!", voice="m10", emotion="angry", strength=1.0)
```

| Emotion | Voice | Audio |
|---|---|---|
| Angry | `m10` | <audio controls src="https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Nano/resolve/main/examples/emotion_angry_m10.wav"></audio> |
| Happy | `f01` | <audio controls src="https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Nano/resolve/main/examples/emotion_happy_f01.wav"></audio> |
| Sad | `f29` | <audio controls src="https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Nano/resolve/main/examples/emotion_sad_f29.wav"></audio> |

- **How it works:** each emotion is a small learned offset on the text and frame features, scaled by `strength`. It changes timing, pitch, voicing and energy, not the timbre directly. `neutral` adds nothing.
- **Training:** fine-tuned from v0.3.1 on 3,204 emotional clips generated with Qwen3-TTS, mixed with the regular training data: 20,000 steps for the acoustic model, then 12,000 GAN steps together with the vocoder.
- **Cleaner output:** vowels no longer drop out into a creak (`voiced_vowels=True`), and a 10 ms fade-out removes the click at the end. Both are on by default.

Measured on 24 voices × 3 unseen sentences per emotion, strength 1.0:

| | Neutral | Angry | Happy | Sad |
|---|---:|---:|---:|---:|
| UTMOS | 4.41 | 4.33 | 4.43 | 4.26 |
| Voice similarity | 106 % | 83 % | 92 % | 96 % |
| Character error rate (Whisper) | 0.0 % | 0.0 % | 0.0 % | 0.0 % |

Voice similarity uses ECAPA: 0 % = another voice of the same sex, 100 % = neutral clone of the same voice. UTMOS is part of the training objective, so read it with care.

**Known limits**
- High voices can still sound slightly scratchy or robotic with strong emotions, for example `f01` happy or `f29` sad.
- Above strength 1.0 the voice drifts away from the original speaker.

### 🚀 What's New in `v0.3.1`
- **More data:** 483k additional synthetic German clips on top of the v0.3 training set.
- **Text side trained too:** text encoder, duration predictor and speaker embeddings were fine-tuned first (20k steps), then the v0.3 GAN recipe ran for 35k steps. v0.3 kept the text side frozen.
- **Closer to the reference voices:** on 353 clips across 72 voices, speaker similarity rises from `0.764` to `0.776` and UTMOS from `4.254` to `4.303`. Word error rate is unchanged within noise (`3.14%` → `3.08%`). UTMOS is part of the training objective, so read it with care.
- In an informal blind listening check the difference to v0.3 was subtle.

### What `v0.3` Introduced (Literature-Driven Hill-Climb, 0% Extra CPU Cost)
1. **WavLM-base-plus Multi-Layer Perceptual & Speaker-Timbre Supervision (*StyleTTS 2* / SLM-TTS):** Trained with frozen `microsoft/wavlm-base-plus` multi-layer feature matching (layers 2, 4, 6, 8, 10, 12) + speaker-timbre cosine consistency (layers 3, 6) for crisp human-like German articulation and voice fidelity across all 74 speakers.
2. **Long-Context 128-Frame (1.37s) Predicted-Prosody E2E:** Trained on 2.7× longer multi-word phrase crops with 50% predicted soft-voicing prosody to close the train–test exposure-bias gap.
3. **Anchored Differentiable SpeechMOS Optimization (*DiffRO*):** Gentle hinged perceptual quality optimization anchored tightly by 45× BigVGAN-v2 Multi-Scale Mel + 12× WavLM Perceptual + 8× Speaker-Timbre + MPD/Complex-STFT Discriminators + Anti-Wrapping Phase Loss (*APNet2*).
4. **Bundled Native German `dizione` G2P (Apache-2.0) + ONNX Vocoder (`7.83 MB`):** Zero `espeak-ng` runtime dependency.

---

## 🌿 Branches & Versions

We keep **`main`** as the **stable** release and develop/archive versions in branches:

| Branch / Revision | Version | Highlights |
|---|---|---|
| **`main`** *(tag `v0.3.3`)* | **v0.3.3** | **6.8M · emotion control: angry, happy, sad** |
| [`v0.3.2`](https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Nano/tree/v0.3.2) *(tag)* | v0.3.2 | 6.8M · first version with emotion control |
| [`v0.3.1`](https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Nano/tree/v0.3.1) *(tag)* | v0.3.1 | 6.8M · `4.437` Avg UTMOS · more data, text side trained too |
| [`v0.3`](https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Nano/tree/v0.3) *(tag)* | v0.3 | 6.8M · `4.403` Avg UTMOS · WavLM Perceptual + Speaker-Timbre + Anti-Wrapping Phase + Anchored DiffRO |
| [`v0.2`](https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Nano/tree/v0.2) | v0.2 | 6.8M · +5,415 modern German Tech/Anglicism utterances (`5.50%` WER, `8.20%` Tech WER) |
| [`v0.1`](https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Nano/tree/v0.1) | v0.1 | 6.8M · Initial Anti-Metallic NSF-iSTFTNet + bundled `dizione` German G2P |
| [`baseline`](https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Nano/tree/baseline) | Baseline | 4.56M · Original cepstral TinyVoca baseline (`3.602` Low UTMOS) |

To load a specific version: `snapshot_download("SebastianBodza/Kartoffel-TinyVoca-Nano", revision="v0.3")`

Larger sibling (v0.4–v0.6, 13M, emotions): [SebastianBodza/Kartoffel-TinyVoca-Small](https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Small)

---

## 🎧 Audio Samples (`v0.3.1`)

| Voice | Style & Text | Audio (`v0.3.1`) |
|---|---|---|
| **`m10`** | **Deep male** — *"Sechs Komma acht Millionen Parameter. Glasklare deutsche Stimmen — ganz ohne Cloud, direkt lokal auf deiner CPU."* | <audio controls src="https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Nano/resolve/main/examples/m10_male_deep.wav"></audio> |
| **`f01`** | **Clear female** — *"Vierundsiebzig Stimmen in nur sechsundzwanzig Megabyte — fünfzehnfach in Echtzeit auf einer einzigen CPU!"* | <audio controls src="https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Nano/resolve/main/examples/f01_female_clear.wav"></audio> |
| **`m22`** | **Casual male** — *"Ob Streaming, Podcast, Smartphone oder Laptop: Moderne Software braucht heute keine riesige Cloud mehr."* | <audio controls src="https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Nano/resolve/main/examples/m22_male_casual.wav"></audio> |
| **`f29`** | **Warm storyteller** — *"Tief im verwunschenen Wald, wo die Bäume uralte Geheimnisse flüsterten, lebte eine kleine Kartoffel, die alle Stimmen verstand."* | <audio controls src="https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Nano/resolve/main/examples/f29_female_warm.wav"></audio> |
| **`m07`** | **Male narrator** — *"Da alle Vorverhandlungen ähnlich beginnen und durchaus erst die weitere Entwicklung den Wert dieser Vorverhandlungen zeigt, bleiben wir geduldig."* | <audio controls src="https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Nano/resolve/main/examples/m07_male_narrator.wav"></audio> |
| **`s01`** | **News anchor** — *"Guten Morgen, hier ist die Zusammenfassung der wichtigsten Nachrichten des Tages aus Wissenschaft, Software und künstlicher Intelligenz."* | <audio controls src="https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Nano/resolve/main/examples/s01_news_anchor.wav"></audio> |

---

## 📊 4-Axis Frontier Hill-Climb Benchmarks (48-Sentence German Hold-Out Suite)

| Version | Size | Low-Male UTMOS ↑ | Female UTMOS ↑ | Hard Tech/Anglicisms UTMOS ↑ | **Avg UTMOS ↑** | Low `hop14` ↓ | WavLM Spk Sim ↑ | 1-Thread CPU Speed |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Baseline `TinyVoca` (`expanded_all`) | `17.5 MB` | `3.602` | `4.059` | — | — | `-3.21 dB` | — | `55.5×` RT |
| **Studio Ground Truth** | — | `4.174` | `4.273` | — | — | `-1.99 dB` | — | — |
| `Kartoffel-TinyVoca-v0.1` | `25.97 MB` | `4.198` | `4.243` | — | — | `-3.27 dB` | — | `15.7×` RT |
| `Kartoffel-TinyVoca-v0.2` | `25.97 MB` | `4.223` | `4.229` | `4.168` | `4.207` | `-3.87 dB` | `0.7568` | `15.7×` RT |
| `Kartoffel-TinyVoca-v0.3` | `25.97 MB` | `4.391` | `4.422` | `4.397` | `4.403` | `-3.10 dB` | `0.7537` | `15.7×` RT (E2E) · `19.3×` RT (ONNX Voc) |
| **`Kartoffel-TinyVoca-v0.3.1`** | **`25.97 MB`** | **`4.439`** | **`4.437`** | **`4.435`** | **`4.437`** | `-0.95 dB` | **`0.7617`** | `15.4×` RT (E2E) |

---

## 👨‍💻 Installation & Usage

```bash
pip install torch safetensors soundfile huggingface_hub numpy
```

```python
import sys
import soundfile as sf
from huggingface_hub import snapshot_download

repo_dir = snapshot_download("SebastianBodza/Kartoffel-TinyVoca-Nano")
sys.path.insert(0, repo_dir)

from kartoffel_tinyvoca import KartoffelTinyVoca

# Uses bundled German dizione G2P automatically (no espeak-ng required!)
tts = KartoffelTinyVoca.from_pretrained(repo_dir, device="cpu")
wav = tts.synthesize("Sechs Komma acht Millionen Parameter. Glasklare deutsche Stimmen — ganz ohne Cloud!", voice="m10")
sf.write("kartoffel.wav", wav, tts.sample_rate)
```

### ⚡ ONNX, without PyTorch (`onnx/acoustic.onnx` + `onnx/vocoder.onnx`)

The full model as two ONNX files: `acoustic.onnx` (18.6 MB, phonemes → mel, variable length) and `vocoder.onnx` (7.8 MB, mel → audio). Both also run in ONNX Runtime Web (WASM).

#### Python

```bash
pip install onnxruntime numpy soundfile huggingface_hub
```

```python
import json, sys
import numpy as np, onnxruntime as ort, soundfile as sf
from huggingface_hub import snapshot_download

repo = snapshot_download("SebastianBodza/Kartoffel-TinyVoca-Nano")
sys.path.insert(0, f"{repo}/src")
from tiny_voca import text
text.set_frontend("own")  # bundled dizione G2P

voices = json.load(open(f"{repo}/config.json"))["speakers"]
emotions = ["neutral", "angry", "happy", "sad"]
acoustic = ort.InferenceSession(f"{repo}/onnx/acoustic.onnx", providers=["CPUExecutionProvider"])
vocoder = ort.InferenceSession(f"{repo}/onnx/vocoder.onnx", providers=["CPUExecutionProvider"])

ph = text.phonemize("Glasklare deutsche Stimmen, ganz ohne Cloud!")
mel, f0, uv, durations = acoustic.run(None, {
    "tokens": np.array([ph.ids], np.int64),
    "stress": np.array([ph.stress], np.int64),
    "speaker": np.array([voices.index("m10")], np.int64),
    "emotion": np.array([emotions.index("happy")], np.int64),
    "strength": np.array([1.0], np.float32),     # emotion strength
    "speed": np.array([1.0], np.float32),        # > 1 is faster
    "noise_scale": np.array([1.0], np.float32),  # keep 1.0; 0.0 makes the mel deterministic
})
wav = vocoder.run(None, {"mel": mel, "f0": f0, "uv": uv})[0][0]
sf.write("kartoffel.wav", wav * 0.92 / np.abs(wav).max(), 24000)
```

#### Browser (ONNX Runtime Web)

There is no official browser version of the pronunciation frontend (G2P) yet. Martin Rauscher ([@Hades32](https://x.com/Hades32)) has ported `dizione` to JavaScript for his [browser demo](https://hades32sbot.github.io/tiny-kartoffel/) ([how it was ported](https://hades32sbot.github.io/tiny-kartoffel/portierung.html)). The demo itself uses v0.1, but the port also fits v0.3.3: its token IDs and stress marks were identical to the Python frontend on 40 test sentences.

```js
import * as ort from "https://cdn.jsdelivr.net/npm/onnxruntime-web@1.23.2/dist/ort.wasm.min.mjs";
import { loadGermanPhonemizer, tokenizePieces } from "./phonemizer.js"; // from Martin's demo, next to its data/ folder

ort.env.wasm.wasmPaths = "https://cdn.jsdelivr.net/npm/onnxruntime-web@1.23.2/dist/";
const repo = "https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Nano/resolve/main";
const voices = (await (await fetch(`${repo}/config.json`)).json()).speakers;
const emotions = ["neutral", "angry", "happy", "sad"];
const acoustic = await ort.InferenceSession.create(`${repo}/onnx/acoustic.onnx`);
const vocoder = await ort.InferenceSession.create(`${repo}/onnx/vocoder.onnx`);
const phonemizer = await loadGermanPhonemizer("./data/");

const int = (a) => new ort.Tensor("int64", BigInt64Array.from(a, BigInt), [a.length]);
const seq = (a) => new ort.Tensor("int64", BigInt64Array.from(a, BigInt), [1, a.length]);
const float = (x) => new ort.Tensor("float32", [x], [1]);

async function synthesize(text, voice = "m10", emotion = "neutral", strength = 1, speed = 1) {
  const ph = tokenizePieces(phonemizer.pieces(text));
  const { mel, f0, uv } = await acoustic.run({
    tokens: seq(ph.ids), stress: seq(ph.stress),
    speaker: int([voices.indexOf(voice)]), emotion: int([emotions.indexOf(emotion)]),
    strength: float(strength), speed: float(speed), noise_scale: float(1),
  });
  return (await vocoder.run({ mel, f0, uv })).wave.data; // Float32Array, 24 kHz mono
}

// Call this from a click handler, browsers block audio before the first click.
async function speak(...args) {
  const wav = await synthesize(...args);
  const ctx = new AudioContext();
  const buffer = ctx.createBuffer(1, wav.length, 24000);
  buffer.copyToChannel(wav, 0);
  const source = ctx.createBufferSource();
  source.buffer = buffer;
  source.connect(ctx.destination);
  source.start();
}
```

#### Inputs and outputs

| `acoustic.onnx` | Type, shape | Meaning |
|---|---|---|
| `tokens`, `stress` | int64 `[1, N]` | phoneme IDs and stress marks from the G2P |
| `speaker` | int64 `[1]` | index in `speakers` of `config.json` |
| `emotion` | int64 `[1]` | 0 neutral, 1 angry, 2 happy, 3 sad |
| `strength` | float32 `[1]` | emotion strength, 1.0 is normal |
| `speed` | float32 `[1]` | 1.0 is normal, higher is faster |
| `noise_scale` | float32 `[1]` | keep 1.0; 0.0 makes the mel deterministic |
| → `mel`, `f0`, `uv` | float32 `[1, T, 80]`, `[1, T]`, `[1, T]` | pass directly to `vocoder.onnx` |
| → `durations` | int64 `[1, N]` | frames per token (256 samples each) |

`vocoder.onnx` returns `wave`, float32 `[1, T*256]`, 24 kHz mono.

**Limits:** the input length is variable, up to 512 tokens or 32 seconds of audio (3000 frames) per call. The graph does not check this, so split longer texts into sentences. Batch size is 1.

---

## 🗣️ Available Voices (74 Total)

- **Female (`26`):** `f01`, `f02`, `f03`, `f04`, `f05`, `f06`, `f07`, `f11`, `f12`, `f13`, `f14`, `f15`, `f16`, `f18`, `f19`, `f20`, `f21`, `f24`, `f25`, `f26`, `f27`, `f28`, `f29`, `f30`, `f31`, `f32`
- **Male (`25`):** `m02`, `m03`, `m04`, `m06`, `m07`, `m08`, `m09`, `m10`, `m11`, `m12`, `m13`, `m14`, `m15`, `m16`, `m17`, `m20`, `m21`, `m22`, `m24`, `m25`, `m26`, `m27`, `m29`, `m30`, `m32`
- **Studio / Narrator (`23`):** `s01`, `s02`, `s03`, `s04`, `s05`, `s06`, `s07`, `s08`, `s09`, `s10`, `s11`, `s12`, `s13`, `s14`, `s15`, `s16`, `s17`, `s18`, `s19`, `s20`, `s21`, `s22`, `s23`

---

## 🧠 Training Details
- **Hardware:** 2× NVIDIA RTX 3090, 100% autonomously researched, hill-climbed, and trained by **Gemini Neon**.
- **License:** [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/)
