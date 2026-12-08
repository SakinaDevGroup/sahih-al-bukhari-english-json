# Sahih al-Bukhari in English — JSON

<p align="center"><b>English</b> &nbsp;·&nbsp; <a href="README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="README.tg.md">Тоҷикӣ</a></p>

**The complete Sahih al-Bukhari in the English translation of Dr. Muhammad Muhsin Khan: 97 books, 3,854 chapters (bab) and 7,252 hadiths in sunnah.com numbering. One clean JSON file, ready for apps, search and offline reading.**

| | |
|---|---|
| **GitHub** | https://github.com/SakinaDevGroup/sahih-al-bukhari-english-json |
| **Hugging Face** | https://huggingface.co/datasets/SakinaDevGroup/sahih-al-bukhari-english-json |
| **Used by** | [SAKINA Quran](https://github.com/SakinaDevGroup/SakinaQuranDesktop) (the Hadith section, in English) |

## Files

| File | Size | What it is |
|---|---|---|
| [`data/sahih-al-bukhari-english.json`](data/sahih-al-bukhari-english.json) | 4.6 MB | The collection, readable (indented) |
| [`data/sahih-al-bukhari-english.json.gz`](data/sahih-al-bukhari-english.json.gz) | 1.3 MB | The same data, compact and gzipped — what apps download |
| [`manifest.json`](manifest.json) | | Version, size and SHA-256 of the `.gz` file |

## Format

```json
{
  "lang": "en",
  "title": "Sahih al-Bukhari",
  "author": "Imam Muhammad ibn Ismail al-Bukhari",
  "translator": "Dr. Muhammad Muhsin Khan",
  "source": "https://sunnah.com/bukhari",
  "totals": { "books": 97, "chapters": 3854, "hadiths": 7252 },
  "books": [
    {
      "key": "2", "number": 2, "sub": null, "title": "Belief", "notice": null,
      "chapters": [
        { "n": 1, "title": "Your invocation means your faith",
          "h": [[8, "Narrated Ibn 'Umar: Allah's Messenger (ﷺ) said: Islam is based on ..."]] }
      ]
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `books[].number` / `key` | Book (kitab) number, 1–97, as on sunnah.com |
| `books[].title` | Book title in English |
| `books[].chapters[].n` | Chapter (bab) number inside the book |
| `books[].chapters[].title` | Chapter title (the "Chapter:" prefix removed; untitled babs are called "Chapter") |
| `books[].chapters[].h` | Hadiths: `[number, text]` pairs |
| `sub`, `notice` | Always `null` here (kept so the file has the same shape as SAKINA's Tajik and Russian collections) |

**Numbering.** Numbers are sunnah.com's (1–7563). Where sunnah.com shows several numbers as one hadith (for example 272 and 273, or 299–301), the hadith is listed once, under its first number; variant wordings numbered like 402b follow the main text of the same number after a blank line.

## manifest.json

```json
{ "id": "sahih-al-bukhari-english-json", "version": "1.0.0", "format": 1,
  "files": { "en": { "path": "data/sahih-al-bukhari-english.json.gz", "size": 1262307, "sha256": "86c795f2…" } } }
```

Apps can read the manifest first, download the file from GitHub or Hugging Face, and check the SHA-256 before using it. A new `sha256` means a corrected file.

## Download and use

```bash
curl -LO https://raw.githubusercontent.com/SakinaDevGroup/sahih-al-bukhari-english-json/main/data/sahih-al-bukhari-english.json.gz
```

```python
import gzip, json
data = json.loads(gzip.open("sahih-al-bukhari-english.json.gz").read())
for book in data["books"]:
    for chapter in book["chapters"]:
        for number, text in chapter["h"]:
            ...
```

## Sources

| What | From |
|---|---|
| Hadith texts (Muhsin Khan translation), book and hadith numbers | [meeAtif/hadith_datasets](https://huggingface.co/datasets/meeAtif/hadith_datasets) on Hugging Face (MIT), collected from [sunnah.com/bukhari](https://sunnah.com/bukhari) |
| Book titles | [fawazahmed0/hadith-api](https://github.com/fawazahmed0/hadith-api) (Unlicense) |
| Chapter (bab) titles | [ghazaliDev/Sahih_Al-Bukhari](https://huggingface.co/datasets/ghazaliDev/Sahih_Al-Bukhari) on Hugging Face |

SAKINA joined these into one file: hadiths grouped by book and chapter, whitespace cleaned, Unicode NFC. The wording of the translation is not changed.

## License

The way the data is put together here is shared under the MIT license (see [LICENSE](LICENSE)), like the dataset it is built from. The English translation is the work of Dr. Muhammad Muhsin Khan; it is shared as published on sunnah.com, for reading and study. Please name the translator and sunnah.com when you use it.
