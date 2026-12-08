# Саҳеҳи Бухорӣ бо забони англисӣ — JSON

<p align="center"><a href="README.md">English</a> &nbsp;·&nbsp; <a href="README.ru.md">Русский</a> &nbsp;·&nbsp; <b>Тоҷикӣ</b></p>

**«Саҳеҳ»-и пурраи Имом Бухорӣ бо тарҷумаи англисии д-р Муҳаммад Муҳсин Хон: 97 китоб, 3 854 боб ва 7 252 ҳадис бо рақамгузории sunnah.com. Як файли тозаи JSON — барои барномаҳо, ҷустуҷӯ ва хондан бе интернет.**

| | |
|---|---|
| **GitHub** | https://github.com/SakinaDevGroup/sahih-al-bukhari-english-json |
| **Hugging Face** | https://huggingface.co/datasets/SakinaDevGroup/sahih-al-bukhari-english-json |
| **Истифода мешавад дар** | [SAKINA Quran](https://github.com/SakinaDevGroup/SakinaQuranDesktop) (бахши «Ҳадисҳо» бо забони англисӣ) |

## Файлҳо

| Файл | Ҳаҷм | Чист |
|---|---|---|
| [`data/sahih-al-bukhari-english.json`](data/sahih-al-bukhari-english.json) | 4,6 МБ | Маҷмӯа дар шакли хонданбоб (бо фосилаҳо) |
| [`data/sahih-al-bukhari-english.json.gz`](data/sahih-al-bukhari-english.json.gz) | 1,3 МБ | Ҳамон маълумот, фишурдашуда (gzip) — барномаҳо инро мегиранд |
| [`manifest.json`](manifest.json) | | Версия, ҳаҷм ва SHA-256-и файли `.gz` |

## Формат

Сохтор: `books` → `chapters` → `h`; ҳар ҳадис ҷуфти `[рақам, матн]` аст.

| Майдон | Маъно |
|---|---|
| `books[].number` / `key` | Рақами китоб, 1–97, мисли sunnah.com |
| `books[].title` | Номи китоб бо англисӣ |
| `books[].chapters[].n` | Рақами боб дар дохили китоб |
| `books[].chapters[].title` | Номи боб (бе «Chapter:»; бобҳои беном — «Chapter») |
| `books[].chapters[].h` | Ҳадисҳо: ҷуфтҳои `[рақам, матн]` |
| `sub`, `notice` | Дар ин ҷо ҳамеша `null` (то шакл бо маҷмӯаҳои тоҷикӣ ва русии SAKINA якхела бошад) |

Намуна — дар [README-и англисӣ](README.md#format).

**Рақамгузорӣ.** Рақамҳо мисли sunnah.com (1–7563). Агар sunnah.com якчанд рақамро ҳамчун як ҳадис нишон диҳад (масалан, 272 ва 273 ё 299–301), ҳадис як бор — зери рақами аввал оварда шудааст; вариантҳое, ки рақамашон мисли 402b аст, пас аз матни асосии ҳамон рақам бо сатри холӣ меоянд.

## manifest.json

Дар он `id`, `version`, `format` ва `files.en` — роҳ, ҳаҷм ва SHA-256-и файли `.gz` ҳаст. Барнома аввал манифестро мехонад, файлро аз GitHub ё Hugging Face мегирад ва SHA-256-ро месанҷад. `sha256`-и нав — яъне файли ислоҳшуда.

## Боргирӣ

```bash
curl -LO https://raw.githubusercontent.com/SakinaDevGroup/sahih-al-bukhari-english-json/main/data/sahih-al-bukhari-english.json.gz
```

## Манбаъҳо

| Чӣ | Аз куҷо |
|---|---|
| Матни ҳадисҳо (тарҷумаи Муҳсин Хон), рақамҳои китобу ҳадисҳо | [meeAtif/hadith_datasets](https://huggingface.co/datasets/meeAtif/hadith_datasets) дар Hugging Face (MIT), аз [sunnah.com/bukhari](https://sunnah.com/bukhari) ҷамъ шудааст |
| Номи китобҳо | [fawazahmed0/hadith-api](https://github.com/fawazahmed0/hadith-api) (Unlicense) |
| Номи бобҳо | [ghazaliDev/Sahih_Al-Bukhari](https://huggingface.co/datasets/ghazaliDev/Sahih_Al-Bukhari) дар Hugging Face |

SAKINA инҳоро дар як файл ҷамъ кард: ҳадисҳо аз рӯи китоб ва боб гурӯҳбандӣ шуданд, фосилаҳо тоза шуданд, Unicode NFC. Матни тарҷума тағйир дода нашудааст.

## Иҷозатнома

Сохтор ва ҷамъоварии маълумот — бо иҷозатномаи MIT (нигаред [LICENSE](LICENSE)), мисли маҷмӯаи аслӣ. Тарҷумаи англисӣ асари д-р Муҳаммад Муҳсин Хон аст; он ҳамон тавре, ки дар sunnah.com нашр шудааст, барои хондан ва омӯзиш оварда мешавад. Ҳангоми истифода номи мутарҷим ва sunnah.com-ро зикр кунед.
