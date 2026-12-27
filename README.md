# TinyVocaResources

Resources that [Tiny Voca Fast for Android](https://github.com/Smit-TV/TinyVocaAndroid) and the Tiny Voca Fast add-on download when a
user asks for them.

`voices/` lists the voices, their authors and licenses; the files themselves are in the [releases](https://github.com/Smit-TV/TinyVocaResources/releases).

`dictionaries/` holds the pronunciation dictionaries, one `.tvd` file each. They are data only: words and how they are said. Every
file is converted from an open source; `dictionaries/NOTICE.txt` names the source, author and license of each. The converted files are
under the license of their source.

The programs find a file by its address at one commit and check its size and SHA-256, so files that are here are never changed or
deleted. A changed dictionary gets a new name.

`LANG-english-words.tvd` and `LANG-english-names.tvd` are of another kind, "respell": they do not hold sounds but the spelling with
which a voice of that language says the English word best, such as `find` = `файнд` for Kazakh. The program replaces the word in the
text before the voice reads it. The key `#not` lists the text front ends (`frontend` in the voice list, without `fork:`) that say
English words well by themselves and should not use the file.

`LANG-native-words.tvd` is of the same kind and holds words of the language itself that its voices would say wrong, such as French
`algorithme` or Polish `popcorn`, with a spelling that they read right.

In languages without spaces between words the key `#first` lists the first characters of all words; the other keys are the first two
characters of a word, and their value holds `word=spelling` pairs with spaces between them.

## The .tvd format

Sorted lines `word<TAB>pronunciation`, cut into blocks that are compressed with zlib, then an index of the blocks:

    b"TVD1" | u32 index offset | u32 index size | blocks ... | zlib("first word\toffset\tsize\n" ...)

Numbers are little-endian. The reader is `tvf/lexicon.py` and the converter `scripts/make_dictionaries.py` in the app's repository.
