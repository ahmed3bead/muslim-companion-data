# Muslim Companion — Quran data

`quran_uthmani_v1.json` is downloaded by the Muslim Companion app, with the
user's consent, to read the Quran offline. The app accepts it only if its
SHA-256 is:

```
7efa51993bd5e4c21555043aadb5916ede876564a2d1bec3008b8b97e66b8d06
```

## Source and license

- **Quran text:** Tanzil Project — Quran Text (Uthmani, v1.1),
  https://tanzil.net. Licensed under Creative Commons Attribution 3.0.
  The text is included **verbatim**; changing it is not allowed. The full
  Tanzil copyright notice is kept in the file (`textNotice` field).
  Check updates at https://tanzil.net/updates/
- **Page / juz / surah metadata:** Tanzil Quran Metadata 1.0 (Madinah
  mushaf, 604 pages), Copyright (C) 2008-2009 Tanzil.info, CC BY 3.0.

## Format

```json
{
  "format": 1,
  "source": "...", "url": "https://tanzil.net",
  "textNotice": "<Tanzil copyright notice>",
  "metadataNotice": "...",
  "surahs": [["الفاتحة", "Al-Faatiha", 7, "M"], ...],
  "ayahs":  [[surah, ayah, page, juz, "text"], ...]
}
```

## Versioning

Published versions are immutable and tagged (`v1`). A changed file gets a
new name and tag (`quran_uthmani_v2.json`, `v2`) and a matching app update.

## Tafsir

`tafsir_muyassar_v1.json` — At-Tafsir Al-Muyassar, issued by the King Fahd
Complex for Printing the Holy Quran (Madinah), taken from QuranEnc.com
(`arabic_moyassar`, version **V1.0.1**) without any modification, addition
or deletion, as QuranEnc's terms require. Source:
https://quranenc.com/en/browse/arabic_moyassar — tag `tafsir-v1`.

SHA-256:

```
25246f33406795c253b883cc1e2e1e01836348345e015299a9554ddf60313812
```

Format: `{"version": "V1.0.1", ..., "tafsir": [[surah, ayah, "text"], ...]}`.
When QuranEnc publishes a new version, publish it as a new file/tag and
update the app.
