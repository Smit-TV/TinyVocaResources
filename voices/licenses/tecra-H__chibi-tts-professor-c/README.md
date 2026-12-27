---
license: cc-by-4.0
language:
  - ja
tags:
  - text-to-speech
  - chibi-tts
  - chibi-runtime
---

# chibi-tts professor-c

A Japanese text-to-speech voice for [chibi-runtime](https://www.npmjs.com/package/chibi-runtime), fine-tuned from [simulacra-inc/chibi-tts](https://huggingface.co/simulacra-inc/chibi-tts) with its add-voice procedure.

The `professor-c` voice is a fully synthetic voice (a calm male university professor in his 50s) created for AI interview-practice use. It is not modeled on, and does not imitate, any real person.

## Usage

```js
import { load } from "chibi-runtime/tts";

const speaker = await load("YOUR_HF_USERNAME/chibi-tts-professor-c");
const { audio, sampleRate } = speaker.speak("本日はお越しいただきありがとうございます。", { voice: "professor-c" });
```

The model file is `chibi-runtime/chibi-tts-int4.gguf` (int4, about 3.1 MB) and also contains the original `yamato` and `mio` voices. Japanese reading (chibi-yomi) is fetched from the official model as usual.

## Notes

- Training: 1,000 fine-tuning steps from a synthetic teacher voice.
- Known limitation: some palatalized sounds (e.g. 「にゅ」 in 「入学後」) can sound muffled compared with the original voices.

## License / ライセンス

This model is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
You may use, redistribute, and modify it, including for commercial purposes,
as long as you give appropriate credit (author name and a link to this page).

本モデルは [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja) で公開しています。
クレジット表記（作者名とこのページへのリンク）をしていただければ、商用利用・改変・再配布を含め自由にお使いいただけます。

Note: this model was fine-tuned from chibi-tts with a synthetic teacher voice.
Conditions from the base model (chibi-tts) and the teacher-generation tools may
also apply; please check their respective licenses as well.

なお、本モデルは合成音声を教師として chibi-tts をファインチューニングしたものです。
ベースモデル（chibi-tts）や教師音声生成ツールの条件が引き継がれる可能性があるため、
そちらのライセンスもあわせてご確認ください。
