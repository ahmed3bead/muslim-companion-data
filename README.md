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
