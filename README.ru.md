# Сахих аль-Бухари на английском — JSON

<p align="center"><a href="README.md">English</a> &nbsp;·&nbsp; <b>Русский</b> &nbsp;·&nbsp; <a href="README.tg.md">Тоҷикӣ</a></p>

**Полный «Сахих» аль-Бухари в английском переводе д-ра Мухаммада Мухсина Хана: 97 книг, 3 854 главы (баба) и 7 252 хадиса в нумерации sunnah.com. Один чистый JSON-файл — для приложений, поиска и чтения без интернета.**

| | |
|---|---|
| **GitHub** | https://github.com/SakinaDevGroup/sahih-al-bukhari-english-json |
| **Hugging Face** | https://huggingface.co/datasets/SakinaDevGroup/sahih-al-bukhari-english-json |
| **Используется в** | [SAKINA Quran](https://github.com/SakinaDevGroup/SakinaQuranDesktop) (раздел «Хадисы» на английском) |

## Файлы

| Файл | Размер | Что это |
|---|---|---|
| [`data/sahih-al-bukhari-english.json`](data/sahih-al-bukhari-english.json) | 4,6 МБ | Сборник в читаемом виде (с отступами) |
| [`data/sahih-al-bukhari-english.json.gz`](data/sahih-al-bukhari-english.json.gz) | 1,3 МБ | Те же данные, сжатые gzip, — их скачивают приложения |
| [`manifest.json`](manifest.json) | | Версия, размер и SHA-256 файла `.gz` |

## Формат

Структура: `books` → `chapters` → `h`, где каждый хадис — пара `[номер, текст]`.

| Поле | Значение |
|---|---|
| `books[].number` / `key` | Номер книги (китаба), 1–97, как на sunnah.com |
| `books[].title` | Название книги на английском |
| `books[].chapters[].n` | Номер главы (баба) внутри книги |
| `books[].chapters[].title` | Название главы (без префикса «Chapter:»; главы без названия — «Chapter») |
| `books[].chapters[].h` | Хадисы: пары `[номер, текст]` |
| `sub`, `notice` | Здесь всегда `null` (оставлены, чтобы формат совпадал с таджикским и русским сборниками SAKINA) |

Пример — в [английском README](README.md#format).

**Нумерация.** Номера — как на sunnah.com (1–7563). Если sunnah.com показывает несколько номеров одним хадисом (например, 272 и 273 или 299–301), хадис приведён один раз — под первым номером; варианты с номерами вроде 402b идут после основного текста того же номера через пустую строку.

## manifest.json

Содержит `id`, `version`, `format` и `files.en` — путь, размер и SHA-256 файла `.gz`. Приложение читает манифест, скачивает файл с GitHub или Hugging Face и проверяет SHA-256. Новый `sha256` означает исправленный файл.

## Как скачать

```bash
curl -LO https://raw.githubusercontent.com/SakinaDevGroup/sahih-al-bukhari-english-json/main/data/sahih-al-bukhari-english.json.gz
```

## Источники

| Что | Откуда |
|---|---|
| Тексты хадисов (перевод Мухсина Хана), номера книг и хадисов | [meeAtif/hadith_datasets](https://huggingface.co/datasets/meeAtif/hadith_datasets) на Hugging Face (MIT), собраны с [sunnah.com/bukhari](https://sunnah.com/bukhari) |
| Названия книг | [fawazahmed0/hadith-api](https://github.com/fawazahmed0/hadith-api) (Unlicense) |
| Названия глав (бабов) | [ghazaliDev/Sahih_Al-Bukhari](https://huggingface.co/datasets/ghazaliDev/Sahih_Al-Bukhari) на Hugging Face |

SAKINA объединила их в один файл: хадисы сгруппированы по книгам и главам, пробелы очищены, Unicode NFC. Текст перевода не изменён.

## Лицензия

Структура и сборка данных — по лицензии MIT (см. [LICENSE](LICENSE)), как и исходный набор данных. Английский перевод — труд д-ра Мухаммада Мухсина Хана; он приводится так, как опубликован на sunnah.com, для чтения и изучения. При использовании указывайте переводчика и sunnah.com.
