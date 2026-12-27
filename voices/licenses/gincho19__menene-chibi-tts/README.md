---
license: apache-2.0
base_model: simulacra-inc/chibi-tts
language:
  - ja
tags:
  - chibi-runtime
  - chibi-tts
  - tts
---

# menene-chibi-tts

A custom `chibi-tts` voice (`menene`) fine-tuned from `simulacra-inc/chibi-tts` using `chibi-tts add-voice` and quantized to `int4` (`q4`) for browser inference with [chibi-runtime](https://github.com/simulacra-inc/chibi-runtime).

## Voices

- `menene` (added voice)
- `yamato` (base voice)
- `mio` (base voice)

## Usage (`chibi-runtime`)

```js
import { load } from "chibi-runtime/tts";

const speaker = await load("gincho19/menene-chibi-tts");
const { audio, sampleRate } = speaker.speak("おはよ。", { voice: "menene" });
```
