<p align="center"><img src="brand/banner.webp" width="900" alt="Tamil Dictionary Dataset, தமிழ்ச் சொற்களின் திறந்த தரவுத்தொகுப்பு"></p>

# Tamil Dictionary Dataset

Tamil words with their meanings, the places that say them and the accounts of where they come from. Every value names its source.

Look up a word at [tamil.ashwingopalsamy.in](https://tamil.ashwingopalsamy.in).

**70,476** words · **163,810** meanings · **19,670** accounts of origin · release **0.1.1**

| Field | Value |
| --- | --- |
| Word | **நுளம்பு** (nuḷampu), noun |
| English | mosquito; gnat, eye fly; cow-fly |
| Tamil | பெருங்கொசுகு; சிறு கொசுகு; மாட்டு ஈ |
| Place | Eelam |
| Origin, by English Wiktionary | Inherited from \*nuẓVḷ. Cognate with Malayalam നുഴമ്പ് |
| Origin, by the etymology directorate | நுல் → நுள் → நுளம் → நுளம்பு |

One meaning can have a word in each place. For *quickly*, the sources give கெதியா in Jaffna, டக்கென்டு in Batticaloa, வெசயா in Kongu and செணம் in Kumari.

## Load it

```python
from datasets import load_dataset

words = load_dataset("agvel/tamil-dictionary-dataset", split="train")

# Words that a source places in Jaffna
jaffna = words.filter(lambda row: "jaffna" in row["places"])
```

| Table | One row for each |
| --- | --- |
| `words` | entry: the word, how to read it, its meanings, places and origins |
| `meanings` | meaning, synonym or example, with its source, page and licence |
| `origins` | account of where a word comes from. Accounts that disagree stay side by side |

The full records are in [`data/entries.jsonl.gz`](data/entries.jsonl.gz). The [datasheet](docs/datasheet.md) explains the fields and how the words were collected.

## Limits

- It says what the sources say. Speakers have not checked it yet.
- Only 2,510 words are tied to a place. A small number for a place means that less was gathered there, not that it has fewer words.
- Words spelled alike can be separate entries, so 70,476 words make 77,856 entries.
- A language model wrote 827 meanings and 439 parts of speech of Kongu and Eelam words. They are marked `model`.
- 51,262 entries repeat meanings that also stand in the Madras Tamil Lexicon (1924 to 1939). Its copyright is treated as ended. For the parts printed from 1931 on, that is not settled in the United States, and the [datasheet](docs/datasheet.md#the-madras-lexicon) shows how to leave them out.

## Help

If a meaning is wrong or a word from your place is missing, [tell us](https://github.com/agvel-ai/tamil-dictionary-dataset/issues/new?template=word.yml).

## Sources and licence

| Source | By | Entries |
| --- | --- | ---: |
| [Tamil Wiktionary](https://ta.wiktionary.org/) | Wiktionary contributors | 58,122 |
| [Concise etymological dictionary](https://commons.wikimedia.org/wiki/File:செந்தமிழ்ச்_சொற்பிறப்பியல்_பேரகரமுதலி_சுருக்கப்_பதிப்பு.pdf) | Directorate of the Tamil Etymological Dictionary Project | 14,126 |
| [English Wiktionary](https://en.wiktionary.org/), through [kaikki.org](https://kaikki.org/dictionary/Tamil/) | Wiktionary contributors | 8,893 |
| [Dictionary of Tamil verbs](https://commons.wikimedia.org/wiki/File:தமிழ்_வினைச்சொல்_அகரமுதலி.pdf) | Directorate of the Tamil Etymological Dictionary Project | 5,751 |
| [Tamil Wikipedia](https://ta.wikipedia.org/), pages on the Tamil of one place | Wikipedia contributors | 1,099 |
| [Ilankumaranar Tamil Valam](https://ta.wikisource.org/wiki/அட்டவணை:இளங்குமரனார்_தமிழ்வளம்_1.pdf), volume 1 | இரா. இளங்குமரனார் | 890 |
| [Kongu Tamil Vocabulary](https://github.com/agvel-ai/kongu-tamil-dataset) | Ashwin Gopalsamy | 424 |
| Eelam words and places added here | This project | 25 |

The data is under [CC BY-SA 4.0](LICENSE): use it for anything, also commercially, with credit and under the same licence. The credit line and what was changed are in [NOTICE](NOTICE). The images in [`brand/`](brand) are © Ashwin Gopalsamy, all rights reserved.

## Cite

```bibtex
@dataset{gopalsamy_tamil_dictionary_dataset,
  author    = {Gopalsamy, Ashwin},
  title     = {Tamil Dictionary Dataset},
  publisher = {Agvel},
  year      = {2026},
  version   = {0.1.1},
  url       = {https://github.com/agvel-ai/tamil-dictionary-dataset}
}
```

Made by [Ashwin Gopalsamy](https://github.com/ashwingopalsamy). Published by [Agvel](https://github.com/agvel-ai).
