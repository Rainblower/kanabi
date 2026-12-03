# Kanabi: открытые данные / open data

Данные, которые приложение Kanabi производит из KANJIDIC2, JMdict и KanjiVG. Лицензии
этих источников (CC BY-SA) требуют публиковать производные данные на тех же условиях —
здесь они и лежат. Собственные русские переводы, фразы и озвучка приложения сюда не входят.

Data the Kanabi app derives from KANJIDIC2, JMdict and KanjiVG. Their licenses
(CC BY-SA) require derived data to be shared alike, so it is published here. The app’s
own Russian translations, sentences and audio are not part of it.

| Файл / File | Источник / Source | Лицензия / License | Записей / Records |
|---|---|---|---|
| [`kanjidic2/kanji.json`](kanjidic2/kanji.json) | KANJIDIC2 | CC BY-SA 4.0 | 1021 |
| [`kanjidic2/course-kanji.json`](kanjidic2/course-kanji.json) | KANJIDIC2 | CC BY-SA 4.0 | 495 |
| [`jmdict/kanji-examples.json`](jmdict/kanji-examples.json) | JMdict | CC BY-SA 4.0 | 1707 |
| [`jmdict/course-words.json`](jmdict/course-words.json) | JMdict | CC BY-SA 4.0 | 900 |
| [`jmdict/words.json`](jmdict/words.json) | JMdict | CC BY-SA 4.0 | 524 |
| [`jmdict/conj-words.json`](jmdict/conj-words.json) | JMdict | CC BY-SA 4.0 | 181 |
| [`kanjivg/kanji-strokes.json`](kanjivg/kanji-strokes.json) | KanjiVG | CC BY-SA 3.0 | 1021 |

Авторство, лицензия и изменения — в `LICENSE.txt` каждого каталога; версия данных — в
[`manifest.json`](manifest.json). Формат — JSON, одна запись на строку; JSON-поля базы
развёрнуты в массивы.

Attribution, license and changes are in each folder’s `LICENSE.txt`; data version is in
[`manifest.json`](manifest.json). Format: JSON, one record per line.

- JMdict © Electronic Dictionary Research and Development Group — CC BY-SA 4.0, https://www.edrdg.org/wiki/index.php/JMdict-EDICT_Dictionary_Project
- KANJIDIC2 © Electronic Dictionary Research and Development Group — CC BY-SA 4.0, https://www.edrdg.org/wiki/index.php/KANJIDIC_Project
- KanjiVG © Ulrich Apel — CC BY-SA 3.0, https://kanjivg.tagaini.net
