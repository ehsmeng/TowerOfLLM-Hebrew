# TowerOfLLM — Hebrew

This is an experiment by Marcus Engene to solve his own problem: learning
languages efficiently.

The most common Hebrew word forms, taught one at a time in frequency order,
each with short example sentences, English translations, grammar notes and an
audio file. Every sentence uses only words you have already met (an "n+1"
course), so you can read and listen from the first page. Every Hebrew word is
printed with niqqud (vowel points).

> **Status: the first 250 words are complete**, with entries, audio and book.
> This is a proof of concept for a
> right-to-left course; further books of 250 words may follow. The word list ([`json/words.json`](json/words.json)) already ranks
> 5,000 forms in learning order.

- **Book:** `first 250 hebrew words.pdf` — the course as one printable PDF.
- **Audio:** `audio/` — one mp3 per word: the word, then each example
  sentence in Hebrew followed by its English translation.
- **Data:** [`json/`](json) — the same content as structured JSON, for apps,
  flashcard decks or your own tools.

This repo holds only the finished course. The tools that build it live in the
hub repo, [TowerOfLLM](https://github.com/ehsmeng/TowerOfLLM).

## How the course works

- **Each inflected form is its own word.** `הוֹלֵךְ`, `הוֹלֶכֶת` and
  `הוֹלְכִים` (all forms of *to go*) are separate entries, because that is how
  you meet them in real text. Words with suffixes such as `שֶׁלִּי` ("my") and
  `לִי` ("to me") are entries of their own too.
- **Niqqud, in everyday spelling.** Words keep the full spelling of unpointed
  modern Hebrew (*ktiv male*) and add the vowel points, so `סִיפֵּר` ("told")
  without its points is exactly `סיפר` as you will see it in a newspaper. Words
  that are spelled alike but sound different are different entries:
  `סֵפֶר` ("book"), `סָפַר` ("counted"), `סִיפֵּר` ("told").
- **Prefixes are words of their own.** `וְ` ("and"), `הַ` ("the"), `בְּ`
  ("in"), `לְ` ("to"), `מִ` ("from"), `כְּ` ("like") and `שֶׁ` ("that") are
  written joined to the next word; the course teaches each once and counts
  every use toward it, whatever its vowel (`בַּבַּיִת`, `בְּבַיִת`).
- **Frequency order, lightly adjusted.** Words come in the order of how often
  they appear in Hebrew text, with small moves (at most 50 places) so that
  useful sentences are possible early; `כֵּן` ("yes") and `לֹא` ("no") may
  come earlier still.
- **Known words only.** A sentence in entry N uses only words 1 to N. The rare
  exceptions are marked in the data (`"ahead": true`).
- **Grammar when it first appears.** When a sentence first uses a new grammar
  point, a short note explains it.

## Files

Every word has a five-digit learning-order number and keeps it everywhere:

```
first 250 hebrew words.pdf    the book
audio/00001 <word>.mp3        word 1, audio
json/entries/00001 <word>.json  word 1, text: meanings, sentences, translations, notes
json/timings/00001 <word>.json  word 1, when each line of its mp3 starts and ends (for apps)
...
json/words.json               the word list in learning order (with frequency data)
json/grammar.json             the grammar notes, each tied to the entry that introduces it
```

- The number sorts the files into learning order, so `00001` is the first word
  to learn.
- An mp3 and its JSON always share the same name.
- Filenames keep the Hebrew word with its niqqud and are UTF-8, NFC.
- The JSON field names are documented in the hub's
  [`docs/format.md`](https://github.com/ehsmeng/TowerOfLLM/blob/main/docs/format.md).

## How it is made

The word counts come from Tatoeba's Hebrew sentences, which are written
without niqqud: each sentence was pointed and its prefixes split off
automatically by Dicta's open models before counting. The sentences,
translations and notes are written by an LLM (Claude) and checked by script
against the known-words rule. Mistakes can still slip through: corrections are
welcome as issues on the [hub repo](https://github.com/ehsmeng/TowerOfLLM/issues).

## Licence and credits

- **Course content** (the PDF, audio and JSON in this repo) is licensed under
  [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/);
  full text in [LICENSE](LICENSE).
  You may share and adapt it, also commercially, as long as you give credit,
  e.g. "TowerOfLLM Hebrew course, https://github.com/ehsmeng/TowerOfLLM-Hebrew,
  CC BY 4.0".
- **Word frequencies** are derived from Hebrew sentences in the
  [Tatoeba](https://tatoeba.org) collection, licensed under
  [CC BY 2.0 FR](https://creativecommons.org/licenses/by/2.0/fr/). Only word
  counts were used.
  The course sentences were written by an LLM (Claude). Some, especially short
  ones, may coincide with sentences that already exist, in Tatoeba or
  elsewhere.
- **Niqqud and prefix splitting** of the source sentences used Dicta's
  [DictaBERT-large-char-menaked](https://huggingface.co/dicta-il/dictabert-large-char-menaked)
  and [DictaBERT-seg](https://huggingface.co/dicta-il/dictabert-seg)
  (Dicta: The Israel Center for Text Analysis), licensed under
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **Audio voice:** synthetic speech made with Chatterbox Multilingual; the
  Hebrew voice is based on a recording from
  [Google FLEURS](https://huggingface.co/datasets/google/fleurs), licensed
  under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **The audio is synthetic.** No person recorded this course: the Hebrew voice
  was made by imitating a short reference recording of a real speaker
  (credited above), and the English lines use Chatterbox's built-in voice. No
  speaker endorses this project or is affiliated with it.
- The tools that generate the course are MIT-licensed, in
  [TowerOfLLM](https://github.com/ehsmeng/TowerOfLLM).
