# Quran Translations — Urdu, Roman Urdu & English (Kanzul Iman)

Complete Quran translations based on Kanzul Iman (Ala Hazrat's translation), structured as JSON — in Urdu script, Roman Urdu (Latin transliteration), and English.

## Contents

| Translation | Script | File |
|---|---|---|
| Urdu | Urdu (اردو) | `quran-urdu.json` |
| Roman Urdu | Latin transliteration | `kanzuliman-roman.json` |
| English | English | `kanzuliman-en.json` |

All three follow the Kanzul Iman translation lineage — the Urdu original by Ala Hazrat, with Roman transliteration and an English rendering.

## Format

Each file is a JSON object keyed by Surah number (1–114), with each Surah containing its verses:

```json
{
  "1": {
    "name": "Al-Fâtihah (The Opening)",
    "verses": 8,
    "ayahs": {
      "1": "Allah in the name of The Most Affectionate, the Merciful.",
      "2": "All praise unto Allah, Lord of all the worlds."
    }
  }
}
```

## Usage

```javascript
const quranUrdu = require('./quran-urdu.json');
console.log(quranUrdu["1"].ayahs["1"]);
```

## Origin

Extracted from [Dar Al-Malik](https://dar-al-malik-app.netlify.app), an Islamic super-app covering prayer times, Quran, Hadith, and more.

## License

This data is provided for educational and research purposes.
