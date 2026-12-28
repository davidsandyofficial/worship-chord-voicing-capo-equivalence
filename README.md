# Worship Chord Voicing & Capo Equivalence Dataset (v1.0.0)

**[▶ Explore the live data: https://sandymusiclab.com/guitar-capo-guitar-chords-capo-calculator-best-guitar-capos/](https://sandymusiclab.com/guitar-capo-guitar-chords-capo-calculator-best-guitar-capos/)**

[![License: CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey.svg)](LICENSE) [![Live demo](https://img.shields.io/badge/demo-explore%20live-brightgreen)](https://sandymusiclab.com/guitar-capo-guitar-chords-capo-calculator-best-guitar-capos/)

Part of [Sandy Music Lab](https://sandymusiclab.com/).

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25363727.svg)](https://doi.org/10.5281/zenodo.25363727)

Which chord sounds when you play a common open chord shape with a capo: **7 open shapes** (C, D, E, G, A, Am, Em) at **capo frets 0 to 11**, **84 rows**, one per shape and fret, with the sounding chord, its three chord tones, and whether the Sandy Music Lab capo chart lists that combination as one of the easiest ways to play the sounding key. A companion table, `song_key_capo_options.csv` (36 rows), lists the easiest capo options for each of the 12 song keys exactly as published.

- Guitar capo chart and capo calculator: https://sandymusiclab.com/guitar-capo-guitar-chords-capo-calculator-best-guitar-capos/
- Best key for congregational singing (capo options for congregational keys): https://sandymusiclab.com/best-key-for-congregational-singing/
- Hymns on guitar (hymnal key capo table): https://sandymusiclab.com/hymns-on-guitar/
- All free browser tools: https://sandymusiclab.com/tools/

## How the table was made
A capo on fret N raises every open shape by N semitones. For each of the 7 shapes on the Sandy Music Lab capo chart and each fret from 0 to 11, the sounding chord is the shape's root moved up N semitones, keeping major or minor quality.

- **Shapes and frets 0-7** follow the "Guitar Capo Chart" table on the capo chart page (7 shapes x 8 positions = 56 cells).
- **Frets 8-11** extend the same rule so every shape covers all 12 keys; they are marked `on_published_capo_chart = no`.
- **Spellings** follow the capo chart: C#, Eb, F#, Ab, Bb. Chord tones use correct letter names (E major = E-G#-B).
- **Easiest options** come from the "Capo chart by song key: which fret and shapes should you use?" table (12 keys x 3 options = 36). They are copied, not ranked by us; `easiest_option_rank` is the order printed on the page.
- "Voicing" here means the open chord shape family (C, D, E, G, A, Am, Em shapes). The dataset does not list individual fingerings or partial-capo voicings.

## Where this dataset is published
- Zenodo (DOI 10.5281/zenodo.25363727): https://zenodo.org/records/25363727
- Hugging Face: https://huggingface.co/datasets/davidsandyofficial/worship-chord-voicing-capo-equivalence
- GitHub (this repository): https://github.com/davidsandyofficial/worship-chord-voicing-capo-equivalence
- Source page: https://sandymusiclab.com/guitar-capo-guitar-chords-capo-calculator-best-guitar-capos/

## Files
- `data.csv`: the equivalence table, 84 data rows, 10 columns.
- `song_key_capo_options.csv`: easiest capo options per song key, 36 rows, copied from the capo chart page.
- `datapackage.json`: Frictionless Data Package descriptor with the column schema.
- `DATA_DICTIONARY.md`: column definitions.
- `VALIDATION.md`: validation checks and cross-checks against the published page tables.
- `CITATION.cff`, `.zenodo.json`, `LICENSE`, `README_HF.md` (Hugging Face dataset card), `SHA256SUMS`.

## Data dictionary
| Column | Meaning |
|---|---|
| shape | Open chord shape played: C, D, E, G, A (major) or Am, Em (minor), the 7 shapes on the Sandy Music Lab capo chart |
| shape_quality | major or minor |
| capo_fret | Capo fret, 0 (no capo) to 11 |
| sounding_chord | Chord that sounds: the shape moved up by the capo fret, spelled as on the Sandy Music Lab capo chart (C#, Eb, F#, Ab, Bb) |
| sounding_pitch_class | Pitch class of the sounding root, 0 = C to 11 = B |
| chord_tones | The three chord tones of the sounding chord, hyphen-separated, spelled with correct letter names (e.g. E-G#-B) |
| semitones_above_shape | Semitones the sounding chord is above the open shape; equals capo_fret |
| on_published_capo_chart | yes if capo_fret is 0-7 (printed on the Sandy Music Lab capo chart), no for frets 8-11 (same rule extended) |
| listed_as_easiest_option | Major shapes only: yes or no (no = not listed); yes if the capo chart's 'Capo chart by song key' table lists this shape and fret as one of the easiest options for the sounding key; blank for minor shapes |
| easiest_option_rank | Major shapes only: 1-3, the order the option is listed in that table; blank otherwise |

## Notes
- This is a reference for standard tuning with a full capo across all six strings. Partial capos, alternate tunings and barre-chord positions are not covered.
- Key spellings differ between pages and hymnals (for example C#/Db, F#/Gb). Use `sounding_pitch_class` to match keys regardless of spelling.

## License
Creative Commons Attribution 4.0 International (CC BY 4.0): https://creativecommons.org/licenses/by/4.0/

## How to cite
Sandy, D. (2026). *Worship Chord Voicing & Capo Equivalence Dataset* (Version 1.0.0) [Data set]. Sandy Music Lab. https://sandymusiclab.com/guitar-capo-guitar-chords-capo-calculator-best-guitar-capos/

## More open datasets by Sandy Music Lab

- [Guitar String Tension & Gauge Reference](https://github.com/davidsandyofficial/guitar-string-tension-reference): [live data](https://sandymusiclab.com/guitar-string-tension-calculator/)
- [Guitar Effects Pedal Power Draw](https://github.com/davidsandyofficial/guitar-effects-pedal-power-draw): [live data](https://sandymusiclab.com/pedal-power-draw-database/)
- [Worship Song Tempo Dataset](https://github.com/davidsandyofficial/worship-song-tempo-dataset): [live data](https://sandymusiclab.com/worship-song-tempo-study/)

More free guitar and music tools are on [Sandy Music Lab](https://sandymusiclab.com/).
