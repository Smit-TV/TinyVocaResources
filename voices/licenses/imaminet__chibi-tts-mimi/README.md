---
license: apache-2.0
language:
- ja
base_model:
- simulacra-inc/chibi-tts
tags:
- tts
- text-to-speech
- japanese
- wasm
- chibi-tts
- chibi-runtime
- gguf
---

# chibi-tts-mimi

「よみ×みみ」のキャラクター「みみ」の声を追加学習した、[chibi-tts](https://huggingface.co/simulacra-inc/chibi-tts) ベースの超軽量な日本語音声合成（TTS）モデルです。

サーバーへテキストを送らず、ブラウザ内（WebAssembly）や CPU だけで高速に動作します。

- **ライブデモ（ブラウザですぐ試せます）**: https://imaminet.github.io/chibi-tts-mimi/
- **GitHub リポジトリ**: https://github.com/imaminet/chibi-tts-mimi
- **X（よみ×みみ）**: https://x.com/yomimimicf

## 収録ファイル

[`chibi-runtime`](https://github.com/simulacra-inc/chibi-runtime) 専用の量子化済み GGUF ファイルです。

| ファイル名 | 量子化 | サイズ | 備考 |
|---|---:|---:|---|
| `chibi-tts-mimi-int4.gguf` | int4 | 約 3.1 MB | ブラウザ配布向け（軽量） |
| `chibi-tts-mimi-int8.gguf` | int8 | 約 5.1 MB | int4 よりわずかに高精度 |

※ テキストから読み・アクセントを作るには、別途本家の [`chibi-yomi`](https://huggingface.co/simulacra-inc/chibi-yomi) が必要です。

## 特徴・制限

- **用途**: Web ページへの読み上げ組み込みや軽量デモ向け（落ち着いた読み上げ声・24 kHz）。
- **制限**: 感情表現の指定や、「1/4」のような分数の読み上げには対応していません（本家 `chibi-tts` / `chibi-yomi` の仕様に準拠）。

## 学習の概要

- **ベースモデル**: `simulacra-inc/chibi-tts`（Apache-2.0）
- **追加学習方法**: `chibi-tts` の `add-voice` により話者 `mimi` を 1,000 ステップ追加学習（Google Colab T4）
- **教師データ**: 参照音声（`Irodori-TTS-v4.1-Anime` 由来・合成音声）をもとに、`irodori-tts-v5-pdd4` + `w384-48k`（MIT）で生成した音声のうち、HuBERT 音素チェックを通過した 733 文を使用

## ライセンス・利用ガイドライン

- **ライセンス**: **Apache-2.0**（元モデル `simulacra-inc/chibi-tts` からの派生モデルです）
- 個人・商用問わず自由にご利用いただけます。
- **お願い**: 「よみ×みみ」の公式発言になりすます用途や、公序良俗に反する用途でのご利用はお控えください。

## クレジット

- 元モデル・ランタイム: [Simulacra Inc.](https://huggingface.co/simulacra-inc)（`chibi-tts`, `chibi-yomi`, `chibi-runtime` / Apache-2.0）
- 教師データ生成に使用したモデル: `irodori-tts-v5-pdd4`, `w384-48k`, `Irodori-TTS-v4.1-Anime`（MIT）
