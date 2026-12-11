# Bolkey language packs

Add-on languages for the [Bolkey](https://github.com/shrikant-joshi) keyboard's typing keys. The app downloads these files
from this repository (Settings > Languages).

| File | What it does |
|---|---|
| `hinglish-2.tsv.gz` | Hindi words in English letters (kya, hai, accha) for suggestions and autocorrect |
| `hi-phonetic-2.tsv.gz` | Type Hindi in English letters, get Devanagari (namaste to नमस्ते) |
| `mr-phonetic-2.tsv.gz` | The same for Marathi |
| `es` `fr` `de` `pt` `it` `id` `nl` `tr` `pl` `.tsv.gz` | Spanish, French, German, Portuguese, Italian, Indonesian, Dutch, Turkish and Polish words for suggestions and autocorrect, with accents (`esta` gives `está`) |

The `-2` files (Bolkey 0.7.12 and later) hold 150,000 Hindi and Marathi words and 100,000 Hinglish spellings. The files without `-2` are the
first, smaller lists; older Bolkey versions download those, so they stay.

Format: gzipped UTF-8 text. First line `#bolkey-pack 1<TAB>id<TAB>name<TAB>kind`, then `latin<TAB>native<TAB>weight` (0-255).

## Sources and licences

- Spellings: [AI4Bharat Aksharantar](https://huggingface.co/datasets/ai4bharat/Aksharantar), CC BY 4.0.
- Word counts: [Leipzig Corpora Collection](https://wortschatz.uni-leipzig.de/en/download), CC BY 4.0. Hindi: hin_news_2011_1M, hin_news_2020_1M, hin_news_2022_1M, hin_newscrawl_2012_1M, hin_newscrawl_2017_1M, hin_wikipedia_2021_1M, hin_mixed_2019_1M, hin-in_web_2015_1M. Marathi: mar_news_2010_300K, mar_news_2020_300K, mar_newscrawl_2016_300K, mar_wikipedia_2021_300K, mar-in_web_2015_300K. Other languages: `<lang>_news_2023_300K`.
  Citation: D. Goldhahn, T. Eckart and U. Quasthoff, "Building Large Monolingual Dictionaries at the Leipzig Corpora Collection: From 100 to 200 Languages", in Proceedings of the 8th International Language Resources and Evaluation Conference (LREC 2012).
