---
language:
- en
license: apache-2.0
library_name: onnx
pipeline_tag: text-to-speech
tags:
- text-to-speech
- tts
- speech-synthesis
- tiny
- on-device
- english
- onnx
- cpu
- small
datasets:
- abishek-aiml/ada-tts-english-train
---

<div align="center">
  <img src="ada-banner.png" width="70%" alt="ADA" />
</div>
<hr>
<div align="center">
  <a href="https://huggingface.co/abishek-aiml"><img alt="Hugging Face" src="https://img.shields.io/badge/Hugging%20Face-abishek--aiml-ffc107" /></a>
  <a href="https://www.apache.org/licenses/LICENSE-2.0"><img alt="Licence" src="https://img.shields.io/badge/Licence-Apache%202.0-14b8a6" /></a>
</div>

# ADA-TTS 4.5M: tiny English text-to-speech in 21 MB

## Listen

<audio controls src="https://huggingface.co/abishek-aiml/ada-tts-english-4.5m/resolve/main/samples/hello.wav"></audio>

## Introduction

One warm female English voice with 4.5 million parameters. It runs on an ordinary laptop processor, about 150 times faster than
real time, and needs only onnxruntime and numpy. No GPU, no PyTorch, no eSpeak.

Lower is clearer. In every cell the first number is our own recognizer, the second one that is not ours (wav2vec2).

| Voice | Size | LJSpeech sentences | FLORES sentences |
|---|---|---|---|
| **ADA-TTS 4.5M** | 21 MB | 4.6 / 3.0 | 6.9 / 11.4 |
| Kitten TTS mini 0.8 | 78 MB | 4.5 / 2.9 | 6.5 / 11.1 |
| Pocket TTS | 219 MB | 4.7 / 3.0 | 6.8 / 11.3 |
| Kokoro 82M | 327 MB | 4.4 / 2.6 | 6.5 / 11.6 |
| Supertonic 3 | 398 MB | 4.5 / 3.0 | 6.3 / 11.0 |
| Piper, lessac medium | 63 MB | 5.8 / 3.6 | 8.4 / 13.8 |

Ours is clearer than Piper in 4 of 4 checks. No clear difference to Kitten, Pocket TTS and Supertonic in any of 4 checks. Kokoro is clearer than ours in 1 of 4 checks, with no clear difference in the rest.

Word errors %. Every voice read the same 498 LJSpeech and 200 FLORES sentences once, and two speech recognizers wrote down what
they heard. Numbers count as right however they are written. A check is one sentence set with one recognizer. A difference is clear when its 95% interval, drawn over the same sentences, leaves out 0.
Voices under 10 million parameters by others have
not been compared yet. The table measures clarity, not how natural a voice sounds. Every score:
[ada-tts-english-bench](https://huggingface.co/datasets/abishek-aiml/ada-tts-english-bench).

## Use it

```bash
pip install onnxruntime numpy huggingface_hub
hf download abishek-aiml/ada-tts-english-4.5m --local-dir ada-voice
cd ada-voice
python ada_voice.py "Good morning. Did you sleep well?" -o hello.wav
```

```python
from ada_voice import Voice

audio, rate = Voice().speak("Dr. Rao paid $250 at 10:30.")    # float32, 24000 Hz
```

Numbers, money and times are read as words. Long texts are read one sentence at a time.

## Styles (experimental)

`--style warm` is the default. `intimate`, `happy` and `sad` can be tried, but they sound close to each other. Measured by pitch, only
`sad` clearly stands apart.

## How it was made

- Recipe and network: **tiny-voca** (4.5M parameters), trained from scratch for 60,000 steps on one laptop GPU.
- Training speech: 21.4 hours, all synthetic, made with Qwen3-TTS. The voice was designed from a written description; no person was recorded or copied.
- The saved step was chosen on separate validation sentences.

## Limits

- English only, one voice. Text in other scripts is refused.
- Rare names and foreign words can be read wrongly.
- Do not use it to pass off generated speech as a real person's recording.

## Licence and credits

Apache 2.0. Built with **tiny-voca** and its phonemizer **dizione** by Muhammed Nazeem (Apache 2.0; a copy of dizione is in this repo) and
**Qwen3-TTS** by the Qwen team (Apache 2.0). Word sounds from the CMU Pronouncing Dictionary (BSD). Sentences from **SODA** by the Allen Institute
for AI (CC BY 4.0), **LJSpeech** by Keith Ito (public domain) and **Taskmaster** by Google (CC BY 4.0).
