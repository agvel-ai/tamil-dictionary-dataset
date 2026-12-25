# Datasheet

## Files

| File | Holds |
| --- | --- |
| [`words.parquet`](../data/words.parquet) | One row per entry, for reading and searching |
| [`meanings.parquet`](../data/meanings.parquet) | One row per meaning, synonym, example or base form, with its source |
| [`origins.parquet`](../data/origins.parquet) | One row per account of a word's origin |
| [`entries.jsonl.gz`](../data/entries.jsonl.gz) | The full records, one JSON object per line. The three tables are made from it |
| [`sources.json`](../data/sources.json) | Each source, with its credit, licence and number of entries |

Entries are in Tamil dictionary order.

## Fields of a full record

| Field | What it holds |
| --- | --- |
| `id` | Permanent id |
| `headword`, `latin` | The word in Tamil script, and its ISO 15919 romanisation, letter for letter. It shows how a word is written, not how it sounds |
| `kind` | `word`, `form`, `name`, `phrase` or `affix` |
| `pos` | Part of speech, `letter` for the 31 letters of the alphabet, or null where no source gives one |
| `variants` | Other spellings a source gives |
| `senses` | The meanings. Each has English (`gloss_en`), Tamil (`gloss_ta`), `synonyms`, `examples`, `form_of`, `registers`, `topics`, places (`used_in`), marks of old texts that use it (`source_refs`) and `flags` |
| `etymology` | Accounts of origin, never merged. `method` is `crowd` (Wiktionary), `pure-tamil` (the directorate, whose school sets out to show Tamil roots) or `traditional` (older dictionaries) |
| `claims`, `hedged` | In an account: the forms and languages it mentions, and words of doubt found in it, such as "possibly" |
| `records` | The pages and books behind the entry: `source`, `edition`, `revision`, `url`, `licence`, the works a page `cites`, `confirmed_in` where the meaning was found in a printed dictionary, and `verb_class`, the class number a directorate book gives a verb |
| `uses` | `madras-lexicon` where the entry cites, names or matches the Madras Tamil Lexicon |
| `kongu_id` | The id of the same word in the Kongu dataset |

Every value has a `source`, which is the `id` of a record, and an `origin`: `quoted` (the source gives exactly this), `stated` (the source says it in its text) or `model` (a language model wrote it). `shortened` is true where a source's wording was cut or changed, for example to leave out a name given to Tamil or its older stages from outside. `corrected` is true where a misprint was put right.

## The Madras Lexicon

In `words`, `madras_lexicon` says whether an entry uses the Madras Tamil Lexicon, and when the part that has its meaning was printed: `to 1930`, `from 1931`, `undated` where the part is not known, or null where the entry does not use it. To keep only what does not depend on the parts from 1931 on:

```python
words = words.filter(lambda row: row["madras_lexicon"] in (None, "to 1930"))
```

This leaves 41,606 of the 77,856 entries.

## Places

The place is the one a source names. An empty list means that no source names a place, not that the word is used everywhere.

| Place | Key | Words |
| --- | --- | ---: |
| Eelam, no region named | `eelam` | 242 |
| Eelam: Jaffna | `jaffna` | 497 |
| Eelam: Batticaloa | `batticaloa` | 60 |
| Eelam: the hill country | `malaiyaha` | 1 |
| Kumari | `kumari` | 743 |
| Kongu | `kongu` | 422 |
| Nellai | `nellai` | 246 |
| Mugavai | `mugavai` | 112 |
| Madurai | `madurai` | 90 |
| Thanjavur | `thanjavur` | 26 |
| Other places | `chennai` 74, `dindigul` 71, `virudhunagar` 36, `thoothukudi` 31, `theni` 24, `tenkasi` 16, `mayiladuthurai` 14, `sivaganga` 13, `tiruchirappalli` 11, `pudukkottai` 7, `malaysia` 6, `chengalpattu` 4, `bengaluru` 2, `puducherry` 2, `palakkad` 1, `vellore` 1 | |

Labels that name a community of speakers are left out. No community owns a dialect here.

## Flags

| Flag | Means | Entries |
| --- | --- | ---: |
| `same_spelling` | Another entry has this spelling, or two sources could not be matched | 19,242 |
| `gloss_not_aligned` | The page lists Tamil and English meanings without pairing them | 4,694 |
| `quoted_phrase` | The meaning is a phrase cut from a sentence and may keep a case ending | 845 |
| `may_end_with_quotation` | The meaning may end with words of a quoted verse | 464 |
| `word_may_be_split` | A line break in the book may have split a word | 130 |
| `has_other_senses`, `common_meaning_differs` | The usual meaning of the spelling is another one | 92, 64 |
| `cites_old_lexicon` | The source cites the Madras Tamil Lexicon | 64 |
| `place_not_named`, `place_not_mapped`, `label_withheld` | The source calls the word regional without a place, its place has no key here, or its label is left out | 63, 45, 51 |
| `spoken_form` | The everyday spoken form of a standard word | 52 |
| `offensive` | Vulgar, derogatory or offensive | 51 |
| `check_meaning`, `doubtful`, `ocr_doubt` | The meaning or a letter needs checking | 47, 7, 20 |
| `no_open_source` | Added by this project, with no open page or book that gives it yet | 16 |
| `meaning_from_use` | The page uses the word in this sense but does not define it | 13 |
| `used_outside_kongu`, `as_spoken` | Kept from the Kongu dataset | 5, 3 |

## Collection

The sources were read in December 2026 by a program, from the Tamil Wiktionary dump of 1 December 2026, an extract of the English Wiktionary dump of 1 October 2026, pinned revisions of the Wikipedia and Wikisource pages, and the PDFs of the two directorate books.

A word from two sources is joined into one entry when the spelling and part of speech agree and at least one meaning does. Otherwise it stays a separate entry with the flag `same_spelling`.

The Eelam words were listed one by one from the pages that use them, and their meanings were written by a language model. The tables of the Kongu dataset were compiled by a language model.

Many Tamil Wiktionary pages repeat an older dictionary without saying which one. Such a page is in this release only if it names the Madras Tamil Lexicon, or if its meaning was found in the Lexicon, in the Jaffna dictionary of 1842 or in Winslow's of 1862. The printed pages were read by machine, so a match can be wrong. When meanings of other words were tried as a control, false matches came to less than 2%.

What was left out:

- Pages that name a dictionary still in copyright, or one whose terms are not known.
- Pages that seem to repeat a dictionary, but whose meaning was not found in print.
- Six more books of the directorate. Their Wikimedia Commons pages say CC BY-SA 4.0, but the books print a copyright line.
- Word lists that match a web page with no open licence.
- Quotations from verse and prose.

## Maintenance

Corrections are welcome as [issues](https://github.com/agvel-ai/tamil-dictionary-dataset/issues/new?template=word.yml). An id stays the same between releases, and the id of a removed entry is not used again.
