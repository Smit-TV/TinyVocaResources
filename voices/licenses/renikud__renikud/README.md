---
license: cc-by-4.0
language:
- he
tags:
- g2p
- hebrew
- ipa
- onnx
---

# renikud

Hebrew grapheme-to-phoneme (G2P) model. Converts unvocalized Hebrew text to IPA phonemes.

- 85.1% word accuracy on [heb-g2p-benchmark](https://github.com/thewh1teagle/heb-g2p-benchmark)
- Single `.onnx` file, no extra dependencies
- Punctuation-conditional: preserves punctuation when present

## Usage

```python
from renikud_onnx import G2P

g2p = G2P("model.onnx")
print(g2p.phonemize("שלום עולם"))
# → ʃalˈom ʔolˈam
```

## Training

See [thewh1teagle/renikud](https://github.com/thewh1teagle/renikud) for the full training code.

## Citation

```bibtex
@misc{melichov2026renikud,
  title={ReNikud: Audio-Supervised Hebrew Grapheme-to-Phoneme Conversion},
  author={Maxim Melichov and Yakov Kolani and Morris Alper},
  year={2026},
  note={Code and models forthcoming},
}