---
license: apache-2.0
language:
- en
pipeline_tag: text-to-speech
tags:
- text-to-speech
- onnx
- expressive
- prosody
- ssml
---
# Parlando-5M

A lightweight, expressive TTS model with a prosody control layer. Small enough to run in a browser.

Parlando-5M is the first and smallest model of the Parlando family: an English
text-to-speech model you direct with tags. Single words can be stressed, raised or lowered in pitch, made louder or softer,
slowed, drawn out or set off by pauses. Twelve deliveries (happy, tender, tired
and others) can be blended, and breath and whisper act on the voice directly.
The whole model, waveform generator included, has 4.5M parameters and runs in a
web page on one CPU thread, many times faster than real time.

<audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/contrast-EN_F1.wav"></audio>

- Code: https://github.com/DanielSuncost/parlando
- Demo: https://www.suncostlabs.com/parlando
- Phonemizer: [dizione](https://github.com/n4ze3m/dizione)

| | |
|---|---|
| Parameters | 4,543,344 |
| Voices | EN_F1 (warm, low female), EN_F2 (brighter female), EN_M1 (deep male); American English |
| Deliveries | neutral, happy, sad, angry, loud, soft, slow, fast, tender, excited, tired, whisper |
| Output | 24 kHz mono |
| Input | Text with tags, converted to phonemes with dizione |
| Speed | About 80× real time on one CPU thread in PyTorch (200× on four), 35× with ONNX Runtime, 10–20× in a browser |
| Pretrained weights in the model | None |
| License | Apache-2.0 |

## Files

| File | Size | Contents |
|---|---:|---|
| `parlando.pt` | 18.2 MB | PyTorch weights, float32 |
| `onnx/model.onnx` | 23.8 MB | ONNX export, float32, opset 17 |
| `onnx/model.fp16.onnx` | 14.7 MB | The same graph with weights stored as float16 and cast to float32 on load (used by the demo) |
| `config.json` | | Model settings, phoneme vocabulary, voices, delivery presets |
| `phonemizer/` | 5.4 MB | Data files for dizione |
| `samples/` | | The audio on this page |

SHA256:

- `parlando.pt`: `382e24151d05d75d4a2604beb7bbb85d7f02c6db4100a49fa5b1c0be9d7a4e16`
- `onnx/model.onnx`: `1f33f6d4a0edba4b59101905e9c4cf728e73353fee642082875f8de1c4b09a2c`
- `onnx/model.fp16.onnx`: `9db6437b636c1c693cdf371c95b813f01f5d2d794475e069f67a3536937a0f86`

## Samples

The demo's examples. A line tuned by hand for one voice is played in that voice; open "tags" to see its markup.

| Text | Delivery | EN_F1 | EN_F2 | EN_M1 |
|---|---|---|---|---|
| I never said she took the money. I said she might have.<details><summary>tags</summary><code>I &lt;emph&gt;never&lt;/emph&gt; &lt;pitch +4.5st +6st +8st&gt;said&lt;/pitch&gt; she took the money. &lt;pause 400ms/&gt;I said &lt;pitch 0st 0st +2.5st&gt;&lt;length 0.8&gt;she&lt;/length&gt;&lt;/pitch&gt; &lt;pause 10ms/&gt;&lt;emph&gt;&lt;pitch +3st +4st +3st&gt;&lt;length 1.05&gt;might&lt;/length&gt;&lt;/pitch&gt;&lt;/emph&gt; &lt;pitch +1.5st 0st -3.5st&gt;have&lt;/pitch&gt;.</code></details> | neutral | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/contrast-EN_F1.wav"></audio> |  |  |
| Come closer. I know where they hid it. But you can&#x27;t tell any one.<details><summary>tags</summary><code>Come &lt;rate 0.8&gt;&lt;pitch +2st&gt;&lt;length 0.85&gt;clo&lt;/length&gt;&lt;/pitch&gt;&lt;pitch +0.5st&gt;ser&lt;/pitch&gt;.&lt;/rate&gt; &lt;pause 500ms/&gt;&lt;whisper&gt;&lt;rate 0.8&gt;I &lt;emph&gt;know&lt;/emph&gt; where &lt;pitch -1.5st&gt;&lt;length 0.85&gt;they&lt;/length&gt;&lt;/pitch&gt; &lt;pitch +1.5st&gt;&lt;length 1.2&gt;hid&lt;/length&gt;&lt;/pitch&gt; &lt;pitch -2.5st&gt;&lt;length 0.55&gt;it&lt;/length&gt;&lt;/pitch&gt;.&lt;/rate&gt;&lt;/whisper&gt; &lt;pause 530ms/&gt;But &lt;pitch -2st&gt;&lt;length 0.75&gt;you&lt;/length&gt;&lt;/pitch&gt; &lt;pitch +3st +5.5st +7.5st&gt;&lt;length 1.1&gt;can&#x27;t&lt;/length&gt;&lt;/pitch&gt; &lt;pitch +8st&gt;tell&lt;/pitch&gt; &lt;emph&gt;&lt;pitch +7.5st&gt;&lt;length 1.5&gt;a&lt;/length&gt;&lt;/pitch&gt;&lt;pitch +7st +3.5st&gt;&lt;length 0.8&gt;ny&lt;/length&gt;&lt;/pitch&gt;&lt;/emph&gt; &lt;pitch +3st&gt;&lt;length 0.6&gt;one&lt;/length&gt;&lt;/pitch&gt;.</code></details> | neutral |  |  | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/a-secret-EN_M1.wav"></audio> |
| Attention, please! The last train leaves at nine fifteen.<details><summary>tags</summary><code>Attention, please! &lt;pause 200ms/&gt;The &lt;emph&gt;last&lt;/emph&gt; train leaves at &lt;pitch +3st&gt;nine&lt;/pitch&gt; fifteen.</code></details> | loud | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/platform-EN_F1.wav"></audio> | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/platform-EN_F2.wav"></audio> | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/platform-EN_M1.wav"></audio> |
| It&#x27;s been a very, very long day, and I just want to sleep.<details><summary>tags</summary><code>&lt;length 0.8&gt;It&#x27;s&lt;/length&gt; &lt;pitch 0st +0.5st&gt;&lt;length 0.55&gt;&lt;/length&gt;&lt;/pitch&gt; &lt;pitch -1st +6.5st +5st&gt;&lt;length 1.4&gt;been&lt;/length&gt;&lt;/pitch&gt; &lt;pitch 0st -1st 0st&gt;&lt;length 0.85&gt;a&lt;/length&gt;&lt;/pitch&gt; &lt;pitch -5.5st +3.5st -1st&gt;&lt;length 1.65&gt;ve&lt;/length&gt;&lt;/pitch&gt;&lt;pitch -1.83st -2.83st -0.5st&gt;ry&lt;/pitch&gt;, &lt;pause 10ms/&gt;&lt;pitch -6.46st +3.5st +1.29st&gt;&lt;length 1.45&gt;ve&lt;/length&gt;&lt;/pitch&gt;&lt;pitch -1.83st -9.83st -9.83st&gt;&lt;length 0.85&gt;ry&lt;/length&gt;&lt;/pitch&gt; &lt;long 1.4&gt;&lt;pitch -7st -2.5st -3.5st&gt;&lt;length 1.3&gt;long&lt;/length&gt;&lt;/pitch&gt;&lt;/long&gt; &lt;pitch -4.08st -3.58st -2.58st&gt;&lt;length 1.15&gt;day&lt;/length&gt;&lt;/pitch&gt;, &lt;pause 450ms/&gt;&lt;pitch -4.5st&gt;&lt;length 0.8&gt;and&lt;/length&gt;&lt;/pitch&gt; &lt;pitch 0st +3st&gt;&lt;length 0.75&gt;I&lt;/length&gt;&lt;/pitch&gt; &lt;pause 50ms/&gt;&lt;pitch +3.5st +8st +5.83st&gt;&lt;length 1.4&gt;just&lt;/length&gt;&lt;/pitch&gt; &lt;length 0.55&gt;want&lt;/length&gt; &lt;pause 10ms/&gt;&lt;pitch -0.5st&gt;&lt;length 0.7&gt;to&lt;/length&gt;&lt;/pitch&gt; &lt;long 1.6&gt;&lt;pitch -1.5st -11.5st&gt;&lt;length 0.75&gt;sleep&lt;/length&gt;&lt;/pitch&gt;&lt;/long&gt;.</code></details> | tired | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/long-day-EN_F1.wav"></audio> |  |  |
| Oh, that is so good. Can I have another one?<details><summary>tags</summary><code>Oh, that is &lt;long 2.2&gt;&lt;pitch +3st&gt;so&lt;/pitch&gt;&lt;/long&gt; &lt;pitch +6st&gt;&lt;length 1.45&gt;good&lt;/length&gt;&lt;/pitch&gt;. &lt;pause 250ms/&gt;&lt;rate 2.85&gt;&lt;pitch +1st&gt;&lt;length 1.28&gt;Can&lt;/length&gt;&lt;/pitch&gt; &lt;emph&gt;&lt;pitch +5st&gt;&lt;length 1.85&gt;I&lt;/length&gt;&lt;/pitch&gt;&lt;/emph&gt;&lt;/rate&gt; &lt;pitch +1st&gt;&lt;length 0.7&gt;have&lt;/length&gt;&lt;/pitch&gt; &lt;emph&gt;&lt;pitch +2.75st -1st&gt;&lt;length 0.9&gt;a&lt;/length&gt;&lt;/pitch&gt;&lt;pitch +1st +4.5st +1.5st&gt;&lt;length 0.85&gt;no&lt;/length&gt;&lt;/pitch&gt;&lt;pitch +2.5st +5.5st +6st&gt;&lt;length 0.6&gt;ther&lt;/length&gt;&lt;/pitch&gt;&lt;/emph&gt; &lt;pitch +8st +9st +11.5st&gt;&lt;length 0.85&gt;one&lt;/length&gt;&lt;/pitch&gt;?</code></details> | happy |  |  | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/delight-EN_M1.wav"></audio> |
| I asked you three times. Three!<details><summary>tags</summary><code>I asked you &lt;emph 2&gt;three&lt;/emph&gt; times. &lt;pause 300ms/&gt;&lt;pitch +4st&gt;Three!&lt;/pitch&gt;</code></details> | angry | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/three-times-EN_F1.wav"></audio> | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/three-times-EN_F2.wav"></audio> | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/three-times-EN_M1.wav"></audio> |
| It&#x27;s all right. I&#x27;m here now.<details><summary>tags</summary><code>It&#x27;s all right. &lt;pause 300ms/&gt;I&#x27;m here now.</code></details> | tender | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/it-s-all-right-EN_F1.wav"></audio> |  |  |
| It was fantastic. Absolutely wonderful.<details><summary>tags</summary><code>It &lt;pitch -2.5st&gt;&lt;length 0.7&gt;was&lt;/length&gt;&lt;/pitch&gt; &lt;pitch +1.5st&gt;&lt;length 1.2&gt;fan&lt;/length&gt;&lt;/pitch&gt;&lt;emph&gt;&lt;pitch +3st&gt;&lt;length 1.15&gt;tas&lt;/length&gt;&lt;/pitch&gt;&lt;/emph&gt;&lt;pitch -3.5st&gt;&lt;length 0.85&gt;tic&lt;/length&gt;&lt;/pitch&gt;. &lt;pause 350ms/&gt;&lt;pitch +1.5st&gt;Ab&lt;/pitch&gt;&lt;long 1.8&gt;&lt;pitch -3.5st&gt;so&lt;/pitch&gt;&lt;/long&gt;&lt;pitch +4st&gt;&lt;length 1.35&gt;lute&lt;/length&gt;&lt;/pitch&gt;ly &lt;pitch +4st&gt;&lt;pitch +1.5st&gt;won&lt;/pitch&gt;&lt;/pitch&gt;&lt;pitch -1st&gt;der&lt;/pitch&gt;&lt;pitch -3st&gt;ful&lt;/pitch&gt;.</code></details> | happy |  |  | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/syllables-EN_M1.wav"></audio> |
| Not the project... I said project it, like, on the wall.<details><summary>tags</summary><code>&lt;pitch +2.5st&gt;Not&lt;/pitch&gt; the project... I &lt;pitch +3st&gt;&lt;pitch +4.5st&gt;&lt;length 1.5&gt;said&lt;/length&gt;&lt;/pitch&gt;&lt;/pitch&gt; &lt;rate 1.25&gt;&lt;emph&gt;pro&lt;pitch +3.5st&gt;jec&lt;/pitch&gt;t&lt;/emph&gt;&lt;/rate&gt; it, like, on the &lt;emph&gt;&lt;pitch -3st&gt;wall&lt;/pitch&gt;&lt;/emph&gt;.</code></details> | angry |  |  | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/moved-stress-EN_M1.wav"></audio> |
| You&#x27;re leaving tomorrow.<details><summary>tags</summary><code>You&#x27;re &lt;pitch +2st&gt;leaving&lt;/pitch&gt; &lt;pitch -2st&gt;tomorrow&lt;/pitch&gt;.</code></details> | neutral | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/just-a-fact-EN_F1.wav"></audio> | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/just-a-fact-EN_F2.wav"></audio> | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/just-a-fact-EN_M1.wav"></audio> |
| You&#x27;re leaving tomorrow?<details><summary>tags</summary><code>&lt;pitch -6st&gt;&lt;length 0.95&gt;You&#x27;re&lt;/length&gt;&lt;/pitch&gt; &lt;pitch -4.5st -4.5st -0.5st&gt;lea&lt;/pitch&gt;&lt;pitch +2.5st +2.5st +1st&gt;ving&lt;/pitch&gt; &lt;emph&gt;&lt;pitch -1st -2st -2.5st&gt;to&lt;/pitch&gt;&lt;pitch -5st -7st -2.5st&gt;&lt;length 1.15&gt;mor&lt;/length&gt;&lt;/pitch&gt;&lt;pitch +0.5st +4.5st +3st&gt;row&lt;/pitch&gt;&lt;/emph&gt;?</code></details> | excited |  | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/surprised-EN_F2.wav"></audio> |  |
| You&#x27;re leaving tomorrow.<details><summary>tags</summary><code>&lt;pitch +1st&gt;You&#x27;re&lt;/pitch&gt; &lt;long 1.4&gt;&lt;pitch +2st +4st +5st&gt;lea&lt;/pitch&gt;&lt;pitch +3.92st +2.5st -0.5st&gt;&lt;length 0.9&gt;ving&lt;/length&gt;&lt;/pitch&gt;&lt;/long&gt; &lt;pause 10ms/&gt;&lt;pitch -1.92st -2.92st -4st&gt;&lt;length 0.8&gt;to&lt;/length&gt;&lt;/pitch&gt;&lt;pitch -4st -4st -3.92st&gt;&lt;length 0.65&gt;mor&lt;/length&gt;&lt;/pitch&gt;&lt;pitch -3.5st&gt;&lt;length 1.1&gt;row&lt;/length&gt;&lt;/pitch&gt;.</code></details> | sad |  | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/hurt-EN_F2.wav"></audio> |  |
| You&#x27;re leaving tomorrow?<details><summary>tags</summary><code>&lt;pitch -0.5st -2.5st -4st&gt;You&#x27;re&lt;/pitch&gt; &lt;emph&gt;&lt;pitch -0.36st +3.13st +5.83st&gt;&lt;length 1.15&gt;lea&lt;/length&gt;&lt;/pitch&gt;&lt;/emph&gt;&lt;pitch +2.77st +4st +4.85st&gt;&lt;length 1.1&gt;ving&lt;/length&gt;&lt;/pitch&gt; &lt;pause 10ms/&gt;&lt;pitch -0.5st&gt;&lt;length 1.25&gt;to&lt;/length&gt;&lt;/pitch&gt;&lt;emph&gt;&lt;pitch -1.55st -4.1st -0.05st&gt;&lt;length 0.75&gt;mor&lt;/length&gt;&lt;/pitch&gt;&lt;/emph&gt;&lt;pitch +7.42st +9st +11.5st&gt;&lt;length 1.55&gt;row&lt;/length&gt;&lt;/pitch&gt;?</code></details> | angry |  | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/angry-EN_F2.wav"></audio> |  |
| You&#x27;re leaving tomorrow.<details><summary>tags</summary><code>&lt;pitch -1.58st -0.5st +0.5st&gt;&lt;length 2&gt;You&#x27;re&lt;/length&gt;&lt;/pitch&gt; &lt;pause 10ms/&gt;&lt;pitch +0.5st +1st +3.92st&gt;&lt;length 1.5&gt;lea&lt;/length&gt;&lt;/pitch&gt;&lt;pitch +4.25st -2.5st&gt;&lt;length 1.25&gt;ving&lt;/length&gt;&lt;/pitch&gt; &lt;pause 10ms/&gt;&lt;pitch -2.5st&gt;to&lt;/pitch&gt;&lt;pitch -2.75st -3st&gt;&lt;length 1.05&gt;mor&lt;/length&gt;&lt;/pitch&gt;&lt;pitch -2.87st -2st&gt;row&lt;/pitch&gt;.</code></details> | tender | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/gentle-EN_F1.wav"></audio> | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/gentle-EN_F2.wav"></audio> | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/gentle-EN_M1.wav"></audio> |
| Oh, that&#x27;s great.<details><summary>tags</summary><code>&lt;pitch +2st&gt;Oh&lt;/pitch&gt;, that&#x27;s &lt;pitch +5st&gt;great&lt;/pitch&gt;.</code></details> | happy | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/sincere-EN_F1.wav"></audio> | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/sincere-EN_F2.wav"></audio> | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/sincere-EN_M1.wav"></audio> |
| Oh, that&#x27;s great.<details><summary>tags</summary><code>&lt;long 1.6&gt;&lt;pitch -1st&gt;Oh&lt;/pitch&gt;&lt;/long&gt;, &lt;pitch -2st&gt;that&#x27;s&lt;/pitch&gt; &lt;long 1.8&gt;&lt;pitch -4st&gt;great&lt;/pitch&gt;&lt;/long&gt;.</code></details> | tired 0.8 | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/sarcastic-EN_F1.wav"></audio> | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/sarcastic-EN_F2.wav"></audio> | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/sarcastic-EN_M1.wav"></audio> |
| Wait. You did what?<details><summary>tags</summary><code>&lt;pitch +1.5st -6st&gt;&lt;length 1.3&gt;Wait&lt;/length&gt;&lt;/pitch&gt;. &lt;pause 350ms/&gt;&lt;pitch -4st +12st&gt;&lt;length 1.25&gt;You&lt;/length&gt;&lt;/pitch&gt; &lt;pitch +8st -1.5st&gt;did&lt;/pitch&gt; &lt;emph&gt;&lt;pitch -6st +12st&gt;&lt;length 1.2&gt;what&lt;/length&gt;&lt;/pitch&gt;&lt;/emph&gt;?</code></details> | excited |  |  | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/wait-what-EN_M1.wav"></audio> |
| No, no, no. Absolutely not.<details><summary>tags</summary><code>&lt;pitch +9st&gt;No&lt;/pitch&gt;, &lt;pitch +5.5st&gt;no&lt;/pitch&gt;, &lt;rate 0.8&gt;&lt;pitch -5.5st&gt;no&lt;/pitch&gt;.&lt;/rate&gt; &lt;pause 300ms/&gt;&lt;emph&gt;&lt;pitch +6.5st&gt;Ab&lt;/pitch&gt;&lt;/emph&gt;&lt;pitch +2st&gt;so&lt;/pitch&gt;&lt;pitch +2st&gt;lute&lt;/pitch&gt;&lt;pitch +2st&gt;ly&lt;/pitch&gt; &lt;rate 0.8&gt;&lt;pitch -4st&gt;not&lt;/pitch&gt;.&lt;/rate&gt;</code></details> | angry | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/absolutely-not-EN_F1.wav"></audio> |  |  |
| Well, I suppose we could try.<details><summary>tags</summary><code>&lt;long 2&gt;&lt;pitch -7.5st -0.5st&gt;&lt;length 1.1&gt;Well&lt;/length&gt;&lt;/pitch&gt;&lt;/long&gt;, &lt;pause 300ms/&gt;I &lt;pitch 0st -3st&gt;&lt;length 1.75&gt;sup&lt;/length&gt;&lt;/pitch&gt;&lt;long 1.5&gt;&lt;pitch -3st +15st&gt;pose&lt;/pitch&gt;&lt;/long&gt; &lt;pitch -1st -4.5st&gt;&lt;length 0.75&gt;we&lt;/length&gt;&lt;/pitch&gt; &lt;emph&gt;&lt;pitch -4st&gt;&lt;length 0.75&gt;could&lt;/length&gt;&lt;/pitch&gt;&lt;/emph&gt; &lt;pitch -4st +4st&gt;&lt;length 1.2&gt;try&lt;/length&gt;&lt;/pitch&gt;.</code></details> | tired 0.5 | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/i-suppose-EN_F1.wav"></audio> |  |  |
| Really? That&#x27;s amazing!<details><summary>tags</summary><code>&lt;long 1.6&gt;&lt;pitch +6st +10st&gt;Real&lt;/pitch&gt;&lt;pitch +7.5st +12st&gt;ly&lt;/pitch&gt;&lt;/long&gt;? &lt;pause 250ms/&gt;&lt;pitch 0st +3.5st&gt;That&#x27;s&lt;/pitch&gt; &lt;pitch +4st +1.5st&gt;a&lt;/pitch&gt;&lt;emph&gt;&lt;pitch +1.5st +10st&gt;ma&lt;/pitch&gt;&lt;/emph&gt;&lt;pitch +9.5st +3st&gt;zing&lt;/pitch&gt;!</code></details> | happy |  |  | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/really-EN_M1.wav"></audio> |
| Hello? Is anybody there?<details><summary>tags</summary><code>&lt;rate 0.85&gt;&lt;pitch +4st&gt;Hel&lt;/pitch&gt;&lt;pitch +4st +7st&gt;lo&lt;/pitch&gt;? &lt;pause 400ms/&gt;Is &lt;emph&gt;&lt;pitch +2st&gt;&lt;length 0.65&gt;a&lt;/length&gt;&lt;/pitch&gt;&lt;pitch +2st&gt;&lt;length 0.5&gt;ny&lt;/length&gt;&lt;/pitch&gt;&lt;/emph&gt;&lt;pitch +2st&gt;bo&lt;/pitch&gt;&lt;pitch +2st 0st&gt;&lt;length 0.85&gt;dy&lt;/length&gt;&lt;/pitch&gt; &lt;pitch 0st +9st&gt;there&lt;/pitch&gt;?&lt;/rate&gt;</code></details> | soft | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/anybody-there-EN_F1.wav"></audio> |  |  |
| I&#x27;m so sorry... I didn&#x27;t mean it.<details><summary>tags</summary><code>&lt;pitch +1st&gt;&lt;length 0.55&gt;I&#x27;m&lt;/length&gt;&lt;/pitch&gt; &lt;pitch +5.5st&gt;&lt;length 1.3&gt;so&lt;/length&gt;&lt;/pitch&gt; &lt;pitch +8st&gt;&lt;length 1.1&gt;sor&lt;/length&gt;&lt;/pitch&gt;&lt;pitch +4st&gt;&lt;length 1.35&gt;ry&lt;/length&gt;&lt;/pitch&gt;... &lt;pause 70ms/&gt;&lt;pitch +4st&gt;&lt;length 0.45&gt;I&lt;/length&gt;&lt;/pitch&gt; &lt;pitch +6.5st&gt;&lt;length 0.45&gt;didn&#x27;t&lt;/length&gt;&lt;/pitch&gt; &lt;pitch +8.5st&gt;&lt;length 0.9&gt;mean&lt;/length&gt;&lt;/pitch&gt; &lt;pitch +6.5st&gt;&lt;length 0.75&gt;it&lt;/length&gt;&lt;/pitch&gt;.</code></details> | sad |  |  | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/so-sorry-EN_M1.wav"></audio> |
| Guess what! We got the house!<details><summary>tags</summary><code>&lt;pitch +2st&gt;Guess&lt;/pitch&gt; &lt;emph&gt;&lt;pitch +6st&gt;what&lt;/pitch&gt;&lt;/emph&gt;! &lt;pause 250ms/&gt;&lt;rate 1.2&gt;We &lt;pitch +2st&gt;got&lt;/pitch&gt; &lt;pitch +1st&gt;the&lt;/pitch&gt;&lt;/rate&gt; &lt;long 1.6&gt;&lt;pitch +7st&gt;house&lt;/pitch&gt;&lt;/long&gt;!</code></details> | excited | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/guess-what-EN_F1.wav"></audio> | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/guess-what-EN_F2.wav"></audio> | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/guess-what-EN_M1.wav"></audio> |
| I didn&#x27;t say she took the money.<details><summary>tags</summary><code>&lt;emph&gt;&lt;pitch +9st +11.5st +9st&gt;&lt;length 1.4&gt;I&lt;/length&gt;&lt;/pitch&gt;&lt;/emph&gt; &lt;pitch +3.5st +1st -1st&gt;didn&#x27;t&lt;/pitch&gt; &lt;pitch -2st&gt;say&lt;/pitch&gt; &lt;pitch -3st&gt;she&lt;/pitch&gt; &lt;pitch -3st&gt;took&lt;/pitch&gt; &lt;pitch -3st -5st&gt;the&lt;/pitch&gt; &lt;pitch -4.67st -5.09st -6st&gt;&lt;length 0.75&gt;mo&lt;/length&gt;&lt;/pitch&gt;&lt;pitch -4st +5st +7st&gt;ney&lt;/pitch&gt;.</code></details> | neutral |  |  | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/focus-i-EN_M1.wav"></audio> |
| I didn&#x27;t say she took the money.<details><summary>tags</summary><code>I didn&#x27;t say &lt;emph&gt;&lt;pitch +2st +9st +11st&gt;&lt;length 1.2&gt;she&lt;/length&gt;&lt;/pitch&gt;&lt;/emph&gt; &lt;pitch +7st -1st&gt;took&lt;/pitch&gt; &lt;pitch -3st&gt;the&lt;/pitch&gt; &lt;pitch -4st -6st&gt;&lt;length 0.75&gt;mo&lt;/length&gt;&lt;/pitch&gt;&lt;pitch -3.25st +7st +7.75st&gt;ney&lt;/pitch&gt;.</code></details> | neutral |  |  | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/focus-she-EN_M1.wav"></audio> |
| I didn&#x27;t say she took the money.<details><summary>tags</summary><code>I didn&#x27;t &lt;pitch +2.5st&gt;say&lt;/pitch&gt; &lt;pitch -2st&gt;&lt;length 0.75&gt;she&lt;/length&gt;&lt;/pitch&gt; &lt;pitch -3.5st&gt;&lt;length 0.75&gt;took&lt;/length&gt;&lt;/pitch&gt; &lt;pitch -0.29st -2.04st -3.54st&gt;&lt;length 1.1&gt;the&lt;/length&gt;&lt;/pitch&gt; &lt;pitch -3st +2.5st +5st&gt;&lt;length 0.8&gt;mo&lt;/length&gt;&lt;/pitch&gt;&lt;pitch +5st +1st +4st&gt;&lt;length 1.05&gt;ney&lt;/length&gt;&lt;/pitch&gt;.</code></details> | neutral |  |  | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/focus-money-EN_M1.wav"></audio> |
| The dog ate my homework.<details><summary>tags</summary><code>The dog ate my &lt;pitch +9st&gt;&lt;length 1.15&gt;ho&lt;/length&gt;&lt;/pitch&gt;&lt;pitch -3st&gt;me&lt;/pitch&gt;&lt;pitch -3st&gt;work&lt;/pitch&gt;.</code></details> | neutral |  |  | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/broad-focus-EN_M1.wav"></audio> |
| The dog ate my homework.<details><summary>tags</summary><code>The &lt;emph&gt;&lt;pitch +7st&gt;&lt;length 1.2&gt;dog&lt;/length&gt;&lt;/pitch&gt;&lt;/emph&gt; &lt;pitch -3st&gt;ate&lt;/pitch&gt; &lt;pitch -3st&gt;my&lt;/pitch&gt; &lt;pitch -4st&gt;ho&lt;/pitch&gt;&lt;pitch -5st&gt;me&lt;/pitch&gt;&lt;pitch -5st&gt;work&lt;/pitch&gt;.</code></details> | neutral |  |  | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/narrow-focus-EN_M1.wav"></audio> |
| Mary has a red car, and John has a blue car.<details><summary>tags</summary><code>&lt;pitch +1st&gt;Ma&lt;/pitch&gt;&lt;pitch +2.5st&gt;ry&lt;/pitch&gt; &lt;length 0.8&gt;has&lt;/length&gt; &lt;pitch 0st 0st +0.5st&gt;&lt;length 0.75&gt;a&lt;/length&gt;&lt;/pitch&gt; &lt;pitch 0st -5st&gt;&lt;length 0.8&gt;red&lt;/length&gt;&lt;/pitch&gt; &lt;pitch -5st -0.5st +6.5st&gt;&lt;length 0.8&gt;car&lt;/length&gt;&lt;/pitch&gt;, and &lt;pitch +5.5st&gt;John&lt;/pitch&gt; has a &lt;emph&gt;&lt;pitch -0.58st +4.17st +4.92st&gt;&lt;length 1.15&gt;blue&lt;/length&gt;&lt;/pitch&gt;&lt;/emph&gt; &lt;pitch +1st -12st&gt;&lt;length 0.85&gt;car&lt;/length&gt;&lt;/pitch&gt;.</code></details> | neutral |  |  | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/given-natural-EN_M1.wav"></audio> |
| Mary has a red car, and John has a red bike.<details><summary>tags</summary><code>&lt;pitch +1st&gt;Mary&lt;/pitch&gt; &lt;length 0.8&gt;has&lt;/length&gt; &lt;length 0.75&gt;a&lt;/length&gt; &lt;pitch +2.39st +2.72st +4.5st&gt;&lt;length 0.65&gt;red&lt;/length&gt;&lt;/pitch&gt; &lt;pitch +5.5st +4st +12st&gt;&lt;length 1.05&gt;car&lt;/length&gt;&lt;/pitch&gt;, and &lt;pitch +4st&gt;&lt;length 1.1&gt;John&lt;/length&gt;&lt;/pitch&gt; has a &lt;pitch +0.5st +3.5st +2st&gt;&lt;length 1.2&gt;red&lt;/length&gt;&lt;/pitch&gt; &lt;pause 10ms/&gt;&lt;emph&gt;&lt;pitch +1.5st +8st +3.5st&gt;&lt;length 1.15&gt;bike&lt;/length&gt;&lt;/pitch&gt;&lt;/emph&gt;.</code></details> | neutral |  |  | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/given-new-bike-EN_M1.wav"></audio> |
| She&#x27;s coming to the party.<details><summary>tags</summary><code>&lt;pitch +1st&gt;She&#x27;s&lt;/pitch&gt; &lt;pitch +3st&gt;co&lt;/pitch&gt;ming &lt;pitch -1st&gt;to&lt;/pitch&gt; &lt;pitch -1st&gt;the&lt;/pitch&gt; &lt;pitch +4st&gt;par&lt;/pitch&gt;&lt;pitch -4st&gt;ty&lt;/pitch&gt;.</code></details> | neutral |  |  | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/statement-EN_M1.wav"></audio> |
| She&#x27;s coming to the party?<details><summary>tags</summary><code>She&#x27;s co&lt;pitch -1st&gt;ming&lt;/pitch&gt; &lt;pitch -1st&gt;to&lt;/pitch&gt; &lt;pitch -1st&gt;the&lt;/pitch&gt; &lt;pitch -2st&gt;par&lt;/pitch&gt;&lt;pitch +8st&gt;&lt;length 1.2&gt;ty&lt;/length&gt;&lt;/pitch&gt;?</code></details> | neutral |  |  | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/question-EN_M1.wav"></audio> |
| She&#x27;s coming to the party?<details><summary>tags</summary><code>&lt;pitch +1st +6.5st +7.5st&gt;She&#x27;s&lt;/pitch&gt; &lt;pitch +4st&gt;co&lt;/pitch&gt;&lt;pitch +1.5st&gt;ming&lt;/pitch&gt; &lt;length 0.5&gt;to&lt;/length&gt; &lt;pitch -1.67st -4.17st -5.67st&gt;&lt;length 0.9&gt;the&lt;/length&gt;&lt;/pitch&gt; &lt;emph&gt;&lt;pitch -4st +0.5st +4.5st&gt;&lt;length 1.2&gt;par&lt;/length&gt;&lt;/pitch&gt;&lt;pitch +6st +10st&gt;&lt;length 0.9&gt;ty&lt;/length&gt;&lt;/pitch&gt;&lt;/emph&gt;?</code></details> | excited |  |  | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/disbelief-EN_M1.wav"></audio> |
| I didn&#x27;t marry her, because she was wealthy.<details><summary>tags</summary><code>I &lt;pitch -4.5st +3st&gt;&lt;length 0.95&gt;didn&#x27;t&lt;/length&gt;&lt;/pitch&gt; &lt;pitch +3st&gt;mar&lt;/pitch&gt;&lt;pitch +3.5st +0.5st&gt;ry&lt;/pitch&gt; &lt;pitch +1st -1.5st&gt;&lt;length 0.8&gt;her&lt;/length&gt;&lt;/pitch&gt;, &lt;pause 420ms/&gt;be&lt;pitch +1st&gt;cause&lt;/pitch&gt; &lt;pitch +1st&gt;she&lt;/pitch&gt; &lt;pitch -1.5st&gt;was&lt;/pitch&gt; &lt;pitch -3.75st -2.25st&gt;weal&lt;/pitch&gt;&lt;pitch -2st&gt;thy&lt;/pitch&gt;.</code></details> | neutral |  |  | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/not-the-marriage-EN_M1.wav"></audio> |
| I didn&#x27;t marry her because she was wealthy...<details><summary>tags</summary><code>I &lt;pitch +5st +2st&gt;didn&#x27;t&lt;/pitch&gt; &lt;pitch +1.5st +6st&gt;mar&lt;/pitch&gt;&lt;pitch +6.25st +1.75st&gt;ry&lt;/pitch&gt; her because &lt;pitch -2st&gt;she&lt;/pitch&gt; &lt;pitch -5st -8st&gt;was&lt;/pitch&gt; &lt;emph&gt;&lt;pitch -9.25st +5.25st&gt;&lt;length 0.8&gt;weal&lt;/length&gt;&lt;/pitch&gt;&lt;pitch -1.5st +12st&gt;&lt;length 0.85&gt;thy&lt;/length&gt;&lt;/pitch&gt;&lt;/emph&gt;...</code></details> | neutral |  |  | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/not-the-reason-EN_M1.wav"></audio> |
| Two plus three times four.<details><summary>tags</summary><code>&lt;pitch +1st&gt;Two&lt;/pitch&gt; plus &lt;pitch 0st +10st&gt;&lt;length 1.4&gt;three&lt;/length&gt;&lt;/pitch&gt; &lt;pause 300ms/&gt;times &lt;pitch +3st -6st&gt;four&lt;/pitch&gt;.</code></details> | neutral |  |  | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/twenty-EN_M1.wav"></audio> |
| Two plus three times four.<details><summary>tags</summary><code>&lt;pitch 0st +10st&gt;&lt;length 1.4&gt;Two&lt;/length&gt;&lt;/pitch&gt; &lt;pause 300ms/&gt;plus &lt;pitch +2st&gt;three&lt;/pitch&gt; &lt;pitch -1st&gt;&lt;length 0.85&gt;times&lt;/length&gt;&lt;/pitch&gt; &lt;pitch +3st -6st&gt;four&lt;/pitch&gt;.</code></details> | neutral |  |  | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/fourteen-EN_M1.wav"></audio> |
| Oh, that&#x27;s great.<details><summary>tags</summary><code>&lt;pitch +5st&gt;Oh&lt;/pitch&gt;, &lt;pitch +1st&gt;that&#x27;s&lt;/pitch&gt; &lt;pitch +9st&gt;&lt;length 1.15&gt;great&lt;/length&gt;&lt;/pitch&gt;.</code></details> | happy |  |  | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/sincere-praise-EN_M1.wav"></audio> |
| Oh, that&#x27;s great.<details><summary>tags</summary><code>&lt;long 1.6&gt;&lt;pitch -1st&gt;Oh&lt;/pitch&gt;&lt;/long&gt;, &lt;pitch -2st&gt;that&#x27;s&lt;/pitch&gt; &lt;long 1.8&gt;&lt;pitch -4st&gt;great&lt;/pitch&gt;&lt;/long&gt;.</code></details> | tired 0.8 |  |  | <audio controls src="https://huggingface.co/DanielSuncost/parlando-5m/resolve/main/samples/sarcasm-EN_M1.wav"></audio> |

## Tags

| Tag | Effect |
|---|---|
| `<emph>word</emph>`, `<emph 2>…</emph>` | Stress: per level 3 st higher, 3 dB louder and 15% longer (`<pitch>` moves only the pitch) |
| `<pitch +3st>…</pitch>` | Up or down, in semitones (or `-20%`) |
| `<pitch 0st +5st>…</pitch>`, `<pitch 0st -3st +2st>…</pitch>` | A glide from the first pitch to the last across the word or syllable, or a curve through three (a cup or a cap) |
| `<pitch 0st +5st -3st +4st 0st>…</pitch>` | Four or more pitches: a smooth curve through them, evenly spaced across the word or syllable (with `<long>`, a drawn-out "ohhh" that rises and falls) |
| `<glide +4st>…</glide>` | Pitch rises across each word (falls if negative), in semitones from start to end |
| `<loud +4dB>…</loud>` | Louder or softer, in decibels |
| `<rate 0.8>…</rate>` | Slower below 1, faster above (or `80%`) |
| `<long 2>so</long>` | Draws out the stressed vowel |
| `<length 1.4>…</length>` | The whole word or syllable 1.4 times as long |
| `<pause 400ms/>` | A pause between words |
| `<breathy 0.5>…</breathy>` | More air in the voice |
| `<tilt -3dB>…</tilt>` | Darker (negative) or brighter (positive) |
| `<whisper>…</whisper>` | Whispered |
| `fan<emph>tas</emph>tic`, `ab<long 2>so</long>lutely` | Any tag on part of a word acts on that syllable; stress also moves the word's accent there (`<emph>pro</emph>ject`, `pro<emph>ject</emph>`) |

Tags nest, and their effects add up (rates multiply). The SSML spellings
`<emphasis level="strong">`, `<prosody rate pitch volume>` and
`<break time="400ms"/>` are accepted. Unknown tags are dropped.

## Usage

```bash
pip install "parlando[own] @ git+https://github.com/DanielSuncost/parlando"
hf download DanielSuncost/parlando-5m --local-dir parlando
export DIZIONE_DATA=parlando/phonemizer

python -m parlando.infer --checkpoint parlando/parlando.pt --voice EN_F2 --style happy \
  --text "Oh, that is <long 2>so</long> good. <pause 250ms/>Can I have <emph>another</emph> one?" \
  --output good.wav
```

```python
from parlando.infer import load_model, speak_marked
import soundfile as sf

model = load_model("parlando/parlando.pt")
wave, _ = speak_marked(model, "Come closer. <whisper>I know where they hid it.</whisper>", "EN_M1",
                       style={"tender": 0.6, "tired": 0.3})
sf.write("secret.wav", wave.numpy(), 24000)
```

`speak_marked` also takes `speed`, `pitch_shift`, `pitch_range`,
`breathiness` (-1 to 1), `tilt` (dB) and `whisper` (0 to 1) for the whole text.
A curve goes in `contour`, one entry per word: `[semitones, dB, length,
pause ms after]` (trailing items may be left out). Semitones and length may be
lists with one value per spelled syllable: `[[0, 0], [0, 0], [[0, 5, 0], 0, [1, 2, 1]]]`
raises "tas" in "It was fantastic" by 5 semitones and makes it twice as long.
A syllable's semitones may be a `[start, end]` pair for a glide across it, or
`[start, middle, end]` for a curve through the three (a cup or a cap):
`[[0, [2, 8], 0]]` rises through "tas" from +2 to +8, `[[0, [4, -2, 4], 0]]`
dips in its middle; `[[[0, 6]]]` alone rises across the whole word. The demo's timeline writes this form.
The level follows the delivery (loud is louder than soft), with a soft limiter
below full scale.

### ONNX

The graph reads one utterance. Besides the basic inputs (`tokens`,
`stress`, `voice`, `speed`, `pitch_shift`, `pitch_range`) it takes the
expressive controls, which `parlando.markup.utterances` computes from tagged
text:

| Input | Type | Shape | Neutral | Meaning |
|---|---|---|---|---|
| `style` | float32 | [1, 8] | zeros | Delivery vector: a weighted sum of the presets in `config.json` |
| `duration_scale` | float32 | [1, N] | ones | Length factor per phoneme |
| `pauses` | float32 | [1, N] | -1 | Pause frames after word boundaries (-1: as predicted) |
| `word_offsets` | float32 | [1, N, 2] | zeros | Word pitch (log F0) and energy targets |
| `word_mask` | float32 | [1, N] | zeros | Nonzero where a word target is set; different numbers inside one word make each marked syllable a unit of its own |
| `voice_quality` | float32 | [1, N, 3] | zeros | Breathiness, tilt, whisper per phoneme |
| `glides` | float32 | [1, N, 3] | zeros | Pitch change and bend (log F0) across each phoneme's syllable or word, and that unit's number (1, 2, 1, … so neighbours stay apart): offset = change·(x − ½) + bend·((x − ½)² − 1/12) over the unit's voiced frames, x from 0 to 1 |
| `curves` | float32 | [1, N, 16] | zeros | Free pitch curve: 16 zero-mean log-F0 offsets spaced evenly across the unit's voiced vowel frames (set by 4+ point `<pitch>` tags) |

Outputs are `audio` [1, samples] at 24 kHz and `durations` [1, N] in frames of
256 samples. The browser demo shows
the whole path in JavaScript, including the output level per delivery.

## Model

A transformer encoder
(4 blocks) reads phonemes and stress, a duration predictor sets their lengths,
and two frame-level transformers (2 and 5 blocks) predict pitch, voicing,
energy, spectral tilt and aperiodicity in four bands, then the filters of a
source-filter synthesizer (a pulse train and noise shaped by predicted
cepstral filters). All blocks use 192 channels, 4 heads and rotary position
embeddings.

- **Delivery**: an 8-dimensional style vector added to tokens and frames. The
  presets are learned rows of a table; neutral is zero and blends are sums.
- **Word targets**: in training, 35% of the words in half of the utterances get
  their pitch and energy relative to the utterance as an input. At synthesis a
  tag sets the target; the model shapes the word in context, then the exact
  remaining difference is added, so `<pitch +3st>` delivers 3 st.
- **Syllables**: a tag on part of a word acts on that syllable alone. Letters
  are matched to syllables by their vowels, the syllable becomes a unit of its
  own for the word targets, and stress also moves the word's lexical stress
  input. This needs no training (the model learned whole words); it is new and
  has had little listening.
- **Glides**: a rise, fall, cup or cap inside a syllable or word is added to
  the frame pitch after the word targets, as a ramp plus a parabola over the
  syllable's voiced frames, centred on its level. The vocoder follows the pitch track, so the glide is
  heard as asked. No training is involved.
- **Timing**: per-phoneme duration factors and pause lengths, with vowel
  lengthening placed on the stressed vowel.
- **Voice quality in the synthesizer**: breathiness raises the noise share of
  voiced sound along a curve rising with frequency, with the aspiration noise
  pulsed at the pitch period so that it fuses with the voice. Whisper replaces
  the pulses with noise through a smoothed copy of the voice's filter, reshaped
  for turbulence. These act on the synthesizer directly and go beyond the
  training data, which contains no real whispering.

## Training

| | |
|---|---|
| Data | 39,727 synthetic clips, 54.6 hours (validation 1,292 clips, test 1,059) |
| Sentences | The tiny-voca sentence set, read neutrally by every voice, plus style readings of a subset |
| Steps | 100,000 |
| Hardware | One RTX 5090, 6.9 hours |
| Losses | Multi-resolution spectral losses; prosody, tilt and aperiodicity regression; adversarial loss with multi-period and multi-resolution discriminators after step 8,000 |

The three voices were invented from text descriptions with Qwen3-TTS
VoiceDesign, and Fun-CosyVoice3-0.5B read the corpus in each voice, with its
instructions for happy, sad, angry, loud, soft, slow and fast. No recording of a
real speaker was used to make them. Training also included a fourth voice, a
preset speaker of Qwen3-TTS CustomVoice, which read the tender, excited, tired
and whisper styles; it is not part of this release (its rows of the voice
tables are removed), but the shared weights and those four delivery presets
were learned partly from its data. Clips were screened with Whisper
large-v3-turbo (about 6% rejected). Pitch, aperiodicity and tilt targets come
from WORLD analysis, and phoneme durations from forced alignment with
`facebook/wav2vec2-lv-60-espeak-cv-ft`, used only to label the data. Both
teacher models are Apache-2.0.

## Evaluation

### Intelligibility

Word error rate (Whisper large-v3-turbo, 40 held-out sentences per cell).

| Delivery | EN_F1 | EN_F2 | EN_M1 |
|---|---:|---:|---:|
| neutral | 0.4% | 0.9% | 0.9% |
| happy | 0.5% | 0.4% | 0.5% |
| sad | 0.5% | 0.5% | 0.7% |
| angry | 0.5% | 0.5% | 0.5% |
| loud | 0.5% | 0.4% | 0.5% |
| soft | 0.7% | 0.5% | 0.7% |
| slow | 0.4% | 0.5% | 0.5% |
| fast | 1.5% | 0.5% | 0.9% |
| tender | 0.4% | 0.5% | 0.5% |
| excited | 0.4% | 0.5% | 0.5% |
| tired | 0.5% | 0.5% | 0.7% |
| whisper | 0.7% | 0.4% | 0.9% |
| whisper slider 1.0 | 0.5% | 1.1% | 0.9% |
| breath slider 1.0 | 0.5% | 1.1% | 0.9% |

### Tags, measured

On the tagged word, against the same sentence untagged (mean over 6 sentences × 3 voices).

| Tag | Asked for | Pitch | Level | Length |
|---|---|---:|---:|---:|
| Stress | higher, louder, longer | +3.2 st | +2.8 dB | 1.06× |
| Pitch +3 st | +3 st | +3.2 st | +0.4 dB | 0.93× |
| Pitch -3 st | -3 st | -2.4 st | -1.2 dB | 0.94× |
| Louder +4 dB | +4 dB | +0.1 st | +3.7 dB | 0.92× |
| Softer -4 dB | -4 dB | +0.0 st | -3.8 dB | 0.96× |
| Draw out ×2 | longer word | +0.0 st | +0.2 dB | 1.37× |

Pitch is the median F0 of the word (WORLD harvest), level its mean power. Draw out doubles the stressed vowel, so the whole word grows less than twice.

| Tag | Asked for | Measured |
|---|---|---|
| Slower (rate 0.8) | 1.25× as long | 1.19× as long |
| Pause 400 ms | +400 ms | +405 ms (±0) |
| Whisper | no voicing | voiced frames 72% → 3% |
| Breathy 1.0 | more air | 1–4 kHz periodicity 0.42 → 0.17 |

The rate tag scales phonemes; pauses at punctuation keep their length, so a sentence slows a little less than the factor.

### Deliveries against neutral

| Delivery | Pitch | Pitch spread | Length | Level |
|---|---:|---:|---:|---:|
| neutral | +0.0 st | 1.00× | 1.00× | +0.0 dB |
| happy | +2.9 st | 1.07× | 0.89× | +3.4 dB |
| sad | +0.3 st | 0.95× | 0.98× | -1.3 dB |
| angry | +3.3 st | 1.14× | 0.88× | +5.7 dB |
| loud | +5.2 st | 1.19× | 1.00× | +9.6 dB |
| soft | -1.3 st | 0.99× | 1.11× | -5.8 dB |
| slow | -0.6 st | 1.01× | 1.30× | -0.9 dB |
| fast | +0.6 st | 0.93× | 0.57× | +1.5 dB |
| tender | -0.7 st | 1.04× | 0.97× | -3.2 dB |
| excited | +2.0 st | 1.03× | 0.91× | +3.3 dB |
| tired | -1.0 st | 0.95× | 1.09× | -3.0 dB |
| whisper | unvoiced | unvoiced | 0.94× | -9.9 dB |

Deliveries: 3 voices × 10 held-out sentences, level including the per-delivery output gain.

Speed: 193.2× real time on four CPU threads (PyTorch).

No formal listening test has been run.

## Limitations

- English only, three fixed voices, no voice cloning.
- Sound quality is that of a 4.5M-parameter source-filter model: clear but
  audibly synthetic, below larger open models such as Kokoro.
- The training data is synthetic, and the teachers' emotional range is
  limited: tender, excited and tired are mild, and the whisper delivery comes
  from the synthesizer rather than from whispered recordings.
- Lowering pitch under-delivers a little: `<pitch -3st>` measures about -2.4 st.
- Strong settings combined (for example whisper with large pitch moves) can
  sound unnatural.
- Loudness per delivery is set by a fixed gain after synthesis, since the
  training clips were level-normalized.
- The same text and settings always give the same reading.
- Foreign names and unusual spellings are often mispronounced. Numbers,
  abbreviations and homographs depend on the phonemizer.
- No streaming inside an utterance; long text is read sentence by sentence.

## Third-party components

dizione (Apache-2.0; its dictionary comes from CMUdict); Qwen3-TTS VoiceDesign
and CustomVoice and Fun-CosyVoice3-0.5B (Apache-2.0, used to generate the
training audio); `facebook/wav2vec2-lv-60-espeak-cv-ft` (Apache-2.0, alignment
only); Whisper (MIT, screening and evaluation only); WORLD through pyworld
(BSD/MIT, analysis only). The sentences are tiny-voca's: LibriTTS-R
transcripts (CC BY 4.0), Mozilla Common Voice sentences (CC0) and project
templates.

## License

The weights and code are released under Apache-2.0. The files in `phonemizer/`
are derived from the CMU Pronouncing Dictionary and other sources; their
licenses are in `phonemizer/LICENSE.cmudict` and
`phonemizer/LICENSE.homograph-data`.

## Citation

```bibtex
@software{suncost2026parlando,
  author = {Suncost, Daniel},
  title  = {Parlando: a 4.5M-parameter English text-to-speech model directed with tags},
  year   = {2026},
  url    = {https://huggingface.co/DanielSuncost/parlando-5m}
}
```

The base architecture comes from tiny-voca:

```bibtex
@software{nazeem2026tinyvoca,
  author = {Nazeem, Muhammed},
  title  = {tiny-voca: a 4.5M-parameter two-voice English text-to-speech model},
  year   = {2026},
  url    = {https://huggingface.co/n4ze3m/tiny-voca}
}
```
