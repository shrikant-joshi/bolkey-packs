# Bolkey language packs

Add-on languages for the [Bolkey](https://github.com/shrikant-joshi) keyboard's typing keys. The app downloads these files
from this repository (Settings > Languages).

| File | What it does |
|---|---|
| `hinglish.tsv.gz` | Hindi words in English letters (kya, hai, accha) for suggestions and autocorrect |
| `hi-phonetic.tsv.gz` | Type Hindi in English letters, get Devanagari (namaste to नमस्ते) |
| `mr-phonetic.tsv.gz` | The same for Marathi |
| `es` `fr` `de` `pt` `it` `id` `nl` `tr` `pl` `.tsv.gz` | Spanish, French, German, Portuguese, Italian, Indonesian, Dutch, Turkish and Polish words for suggestions and autocorrect, with accents (`esta` gives `está`) |

Format: gzipped UTF-8 text. First line `#bolkey-pack 1<TAB>id<TAB>name<TAB>kind`, then `latin<TAB>native<TAB>weight` (0-255).

## Sources and licences

- Spellings: [AI4Bharat Aksharantar](https://huggingface.co/datasets/ai4bharat/Aksharantar), CC BY 4.0.
- Word counts: [Leipzig Corpora Collection](https://wortschatz.uni-leipzig.de/en/download), CC BY 4.0 (hin_news_2020_1M, mar_news_2020_100K, mar_wikipedia_2021_300K; `<lang>_news_2023_300K` for the other languages).
  Citation: D. Goldhahn, T. Eckart and U. Quasthoff, "Building Large Monolingual Dictionaries at the Leipzig Corpora Collection: From 100 to 200 Languages", in Proceedings of the 8th International Language Resources and Evaluation Conference (LREC 2012).
