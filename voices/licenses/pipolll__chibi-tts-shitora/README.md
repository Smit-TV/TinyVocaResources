---
license: apache-2.0
language:
- ja
tags:
- text-to-speech
- chibi-tts
- add-voice
---

# chibi-tts シトラ声（hinata-shitora）

[simulacra-inc/chibi-tts](https://huggingface.co/simulacra-inc/chibi-tts) の add-voice で、
日向シトラの声を追加したモデルです。声の権利者の許諾のもとで作成・公開しています。

- 教師モデル: Irodori-TTS v5-MF（irodori-cpu）で 748 文を生成し、読みチェック通過 744 文で学習
- 参照音声: 9.28 秒
- 学習: add-voice 標準手順（1,000 ステップ）
- 声の構成: `yamato` / `mio`（土台の声）＋ `shitora`

## ファイル

| ファイル | 内容 |
|---|---|
| `model.safetensors` / `config.json` | Python 用チェックポイント（float32、18.2 MB） |
| `chibi-runtime/chibi-tts-shitora-int8.gguf` | ブラウザ用 int8（4.9 MB） |
| `chibi-runtime/chibi-tts-shitora-int4.gguf` | ブラウザ用 int4（3.0 MB） |
| `samples/` | 試聴用サンプル音声 |

## 使い方（Python）

```sh
hf download <このリポジトリ> --local-dir chibi-tts-shitora
chibi-tts speak --model chibi-tts-shitora --yomi <chibi-yomi> --yomi-words <words.tsv> --voice shitora --text 'はじめまして。' --output shitora.wav
```

ブラウザでは chibi-runtime（npm）から GGUF を読み込んで使えます。

## サンプル

- `samples/shitora-chibi-intro3-pcm.wav` — 自己紹介（長文・抑揚少なめ）
- `samples/shitora-chibi-calm-pcm.wav` — 落ち着いた文
- `samples/shitora-chibi-daily-pcm.wav` — 日常文
- `samples/shitora-chibi-energetic2-pcm.wav` — 元気な呼びかけ（句点版）
- `samples/shitora-teacher-preview-0.wav` / `-1.wav` — 教師（Irodori-TTS）の声
- `samples/baseline-mio.wav` / `baseline-yamato.wav` — 土台の声（比較用）

## 特性と注意

- 落ち着いた読み上げが得意な軽量モデルです。声の質はある程度移っていますが、自然さは教師（Irodori-TTS）には及びません。
- 「！」を含む文では音程が飛ぶことがあります。句点「。」で区切ると安定します。
- 読み（chibi-yomi）側の読み間違いがそのまま出ることがあります。

## ライセンス

Apache-2.0（土台モデル chibi-tts に従います）。
