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
- expressive-tts
- emotion-tts
- conformer
- meanflow
- adaln
- speech-generation
- cpu-tts
- onnx
widget:
- src: examples/m10_happy.wav
  example_title: m10 (Happy · Emotion AdaLN)
- src: examples/m10_angry.wav
  example_title: m10 (Angry · Emotion AdaLN)
- src: examples/f01_excited.wav
  example_title: f01 (Excited · Emotion AdaLN)
---

# 🥔🎭 Kartoffel-TinyVoca-Small · v0.6 („Emotion-Drillinge“)
### 13.06M Expressive Emotion-Conditioned 1-Step MeanFlow German TTS (73 Voices × 8 Emotions · 24.9 MB fp16 · 13.9× RT on 1 CPU Thread)

<img src="https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Small/resolve/main/kartoffel.webp" alt="Kartoffel-TinyVoca Drillinge" width="520" />

<div style="display: flex; align-items: center; gap: 12px; margin: 12px 0;">
  <a href="https://huggingface.co/spaces/SebastianBodza/Kartoffel-TinyVoca">
    <img src="https://huggingface.co/datasets/huggingface/badges/resolve/main/open-in-hf-spaces-sm.svg" alt="Open in HF Spaces" />
  </a>
</div>

**Kartoffel-TinyVoca-v0.6** brings **controllable German emotions + continuous intensity scaling (`emotion_scale`)** to all **73 clean voices** in just **`24.9 MB` fp16** at **`13.9×` realtime on 1 CPU thread**:
- **8 Controllable Emotions:** `neutral`, `happy`, `excited`, `sad`, `angry`, `fearful`, `surprised`, `disgusted` — plus continuous **`emotion_scale`** (`0.0` = strictly neutral → `1.5` = hyper-expressive)!
- **Strictly Disentangled Additive AdaLN-Zero Deltas:** Trained with `style(sp, emo, α) = style_mlp(voices(sp)) + α · (emotion_mlp(emo) − emotion_mlp(neutral))` on **3,002 2-pass-aligned real expressive German clips** from `laion/tts-realspeech-sft-en-de` (`emolia`) + 880h studio replay — transferring **`3.69` semitones** of speaker-independent emotional pitch & pacing modulation onto all 73 studio voices with **zero neutral regression** (`avg_utmos = 4.394`, `low_metal = 1.83`)!

---

## 🎧 Emotion Audio Samples (`v0.6`)

| Voice & Emotion | Text | Audio (`v0.6`) |
|---|---|---|
| **`m10` · `neutral`** | *"Ich kann es kaum glauben, dass wir das heute wirklich geschafft haben."* | <audio controls src="https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Small/resolve/main/examples/m10_neutral.wav"></audio> |
| **`m10` · `happy`** | *"Ich kann es kaum glauben, dass wir das heute wirklich geschafft haben!"* | <audio controls src="https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Small/resolve/main/examples/m10_happy.wav"></audio> |
| **`m10` · `angry`** | *"Ich kann es kaum glauben, dass wir das heute wirklich geschafft haben!"* | <audio controls src="https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Small/resolve/main/examples/m10_angry.wav"></audio> |
| **`m10` · `sad`** | *"Ich kann es kaum glauben, dass wir das heute wirklich geschafft haben."* | <audio controls src="https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Small/resolve/main/examples/m10_sad.wav"></audio> |
| **`f01` · `excited`** | *"Das ist ja der absolute Wahnsinn, schau dir dieses Ergebnis auf deiner CPU an!"* | <audio controls src="https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Small/resolve/main/examples/f01_excited.wav"></audio> |
| **`f01` · `fearful`** | *"Warte mal, hast du dieses seltsame Geräusch draußen im Wald auch gehört?"* | <audio controls src="https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Small/resolve/main/examples/f01_fearful.wav"></audio> |
| **`m22` · `surprised`** | *"Moment mal — das ganze Modell hat wirklich nur fünfundzwanzig Megabyte und acht Emotionen?"* | <audio controls src="https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Small/resolve/main/examples/m22_surprised.wav"></audio> |
| **`s01` · `neutral`** | *"Guten Morgen, hier ist die Zusammenfassung der wichtigsten Nachrichten des Tages aus Wissenschaft, Software und künstlicher Intelligenz."* | <audio controls src="https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Small/resolve/main/examples/s01_neutral_news.wav"></audio> |

---

## 📊 6-Axis Frontier Benchmark (48-Sentence German Hold-Out Suite · Whisper `large-v3-turbo`)

| Model | Params | Size | Avg UTMOS ↑ | Avg WER ↓ | Tech WER ↓ | Avg Spk Sim ↑ | F0 Range (st) ↑ | Low `metal` ↓ | 1-Thread CPU |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Kartoffel-TinyVoca-v0.1` | 6.80M | 26.0 MB | 4.197 | 6.00% | 9.29% | 0.7432 | 11.59 | 2.56 | 15.7× RT |
| `Kartoffel-TinyVoca-v0.2` | 6.80M | 26.0 MB | 4.207 | **5.50%** | **8.20%** | **0.7569** | 12.39 | 1.95 | 15.7× RT |
| `Kartoffel-TinyVoca-v0.3` | 6.80M | 26.0 MB | **4.403** | 5.75% | **8.20%** | 0.7536 | 12.58 | 2.44 | 15.7× RT |
| `Kartoffel-TinyVoca-v0.4` *(Teacher)* | 31.52M | 60.2 MB | 4.369 | 6.25% | 9.29% | 0.7480 | **14.32** | **1.70** | 10.6× RT |
| `Kartoffel-TinyVoca-v0.5` *(1-Step)* | 12.96M | 24.7 MB | 4.388 | 6.00% | 8.74% | 0.7474 | 13.32 | 2.60 | 12.8× RT |
| **`Kartoffel-TinyVoca-v0.6`** *(8 Emotions)* | **13.06M** | **24.9 MB** | **4.394** | **5.25%** | **8.74%** | **0.7486** | **13.11** | **1.83** | **13.9× RT** |

---

## 🗂️ Versions

All small Kartoffel-TinyVoca releases live in this repo. `main` is the newest; older versions are branches, loadable with `revision=`. The 6.8M line (v0.1–v0.3) lives in [SebastianBodza/Kartoffel-TinyVoca-Nano](https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Nano).

| Version | Branch | Notes |
|---|---|---|
| **v0.6** (Emotion-Drillinge) | `main` | 13.06M, 8 emotions + `emotion_scale` |
| v0.5 (Pruned MeanFlow-Drillinge) | [`v0.5`](https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Small/tree/v0.5) | 12.96M, 1-step MeanFlow student |
| v0.4 (Mega-Drillinge) | [`v0.4`](https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-Small/tree/v0.4) | 31.52M Conformer-RoPE + 2-step flow teacher |

```python
repo_dir = snapshot_download("SebastianBodza/Kartoffel-TinyVoca-Small", revision="v0.5")  # older version
```

---

## 👨‍💻 Usage

```python
import sys, soundfile as sf
from huggingface_hub import snapshot_download

repo_dir = snapshot_download("SebastianBodza/Kartoffel-TinyVoca-Small")
sys.path.insert(0, repo_dir)
from kartoffel_tinyvoca_v6 import KartoffelTinyVocaV6

tts = KartoffelTinyVocaV6.from_pretrained(repo_dir, device="cpu")
# Available emotions: neutral, happy, excited, sad, angry, fearful, surprised, disgusted
wav = tts.synthesize(
    "Das ist ja der absolute Wahnsinn, schau dir dieses Ergebnis auf deiner CPU an!",
    voice="m10",
    emotion="excited",
    emotion_scale=1.1,
)
sf.write("kartoffel_v06_excited.wav", wav, tts.sample_rate)
```

---

## 🧠 Training Details
- **Hardware:** 2× NVIDIA RTX 3090 (PyTorch DDP, ~1.5h fine-tune from `v0.5`), 100% autonomously designed and trained by **Gemini Neon**.
- **Data:** `880h` studio German (`73` clean voices, `f04` excluded) + `3,002` high-confidence 2-pass-aligned expressive German clips (`6.0h`, 8 emotions) from `laion/tts-realspeech-sft-en-de` (`emolia`).
- **License:** [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/)
