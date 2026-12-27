# Model attribution and changes

The derived model weights are offered under Apache-2.0. This does not relicense
training texts, dictionaries, upstream code or data. CC BY 4.0 input attribution
and changes follow below. See https://creativecommons.org/licenses/by/4.0/ .

Voca: tiny-voca architecture, https://github.com/n4ze3m/tiny-voca @62e2ade,
Apache-2.0. New German/English weights trained from random initialization; 12
German phones appended without changing English IDs. Both variants use original
80-bin acoustic targets and the original source-filter head; no Vocos or private
speaker model initialization.

Kale: public Nano initialization, KaleComputer/kale-tts-1-nano
@b6ce1887268c3667994fc3b0b2c82887c069915c, Apache-2.0. Shared recipe source:
KaleComputer/kale-tts-1-tiny @69011009e3380f1cc8fe990cbb55b799bde8455a.
Changed to four German synthetic voices with supervised atomic-phone durations,
physical pitch/energy targets and a fixed 25 Hz unvoiced midpoint. The current
weights are not the upstream English model. Upstream lineage/notices are retained
in THIRD_PARTY_NOTICES.md; Nano has no Ettin encoder.

The final public dataset upload revision is not yet reconciled against the fixed
training manifests. The linked dataset is not asserted to be a byte-identical,
completed training-input snapshot. All Qwen generation was local.

## Training-input attribution retained from the dataset release

# Attribution and provenance

This dataset is offered under CC BY 4.0 (see `LICENSE`). The upstream components below carry their own terms; keep this
file, and the notices it names, with any redistribution or derived release.

## Generation models

- Qwen/Qwen3-TTS-12Hz-1.7B-VoiceDesign@5ecdb67327fd37bb2e042aab12ff7391903235d3 - model card declares Apache-2.0. Used to design 64 reference voices from text descriptions only.
- Qwen/Qwen3-TTS-12Hz-0.6B-Base - model card declares Apache-2.0. Used for in-context-learning cloning of each reference over a fixed text set.
  Base-model weights SHA-256 (model.safetensors as used): `180b3b10eb1c9f1b4db7806d5475bae3071c0243c299d49926bab1da3b6946f6`.
  Both repositories publish `license: apache-2.0` in their model-card metadata; neither ships a separate `LICENSE` file.
  No claim is made here beyond that declaration.

## Text sources for the generated corpus

- German training and evaluation sentences: generated locally for this project.
- English sentences: derived from the tiny-voca synthetic text set, **CC BY 4.0**; texts are used unmodified apart from
  the default normalisation described below.
- Text normalisation: [nrmlz](https://github.com/byteowlz/nrmlz) (Apache-2.0), default policy. Phoneme preparation used the Montreal Forced Aligner German
  dictionary v3.0.0, **CC BY 4.0**, via phony; no MFA audio or aligner checkpoint is redistributed here.

## Diagnostic only, not part of this release

- Whisper-large-v3-turbo (MIT) was used to score generated clips against their prompts. No transcript, score or model
  output is redistributed in this dataset.

## Changes made to upstream material

- Sentences were normalised for speech (numbers, abbreviations) before generation; the released `text` field is the exact
  prompt that was synthesised, not the raw upstream sentence.
- Utterances whose duration fell outside the generation gate were dropped; everything else was published as generated.

## No human speech

This dataset contains no recordings of any person. Generation inputs were text descriptions and text sentences only.
