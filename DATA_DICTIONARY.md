# Data dictionary: Worship Chord Voicing & Capo Equivalence Dataset v1.0.0

File: `data.csv` (UTF-8 without BOM, comma-separated, header row, LF line endings), 84 data rows, 10 columns. SHA-256 `0c50b1c5e9799f75607f469901c0b75d1df789d7a22578b23b5dc529bb3a24de`.
Primary key: shape + capo_fret.

| Column | Type | Required | Allowed values / notes |
|---|---|---|---|
| shape | string | yes | Open chord shape played: C, D, E, G, A (major) or Am, Em (minor), the 7 shapes on the Sandy Music Lab capo chart |
| shape_quality | string | yes | major or minor |
| capo_fret | integer | yes | Capo fret, 0 (no capo) to 11 |
| sounding_chord | string | yes | Chord that sounds: the shape moved up by the capo fret, spelled as on the Sandy Music Lab capo chart (C#, Eb, F#, Ab, Bb) |
| sounding_pitch_class | integer | yes | Pitch class of the sounding root, 0 = C to 11 = B |
| chord_tones | string | yes | The three chord tones of the sounding chord, hyphen-separated, spelled with correct letter names (e.g. E-G#-B) |
| semitones_above_shape | integer | yes | Semitones the sounding chord is above the open shape; equals capo_fret |
| on_published_capo_chart | string | yes | yes if capo_fret is 0-7 (printed on the Sandy Music Lab capo chart), no for frets 8-11 (same rule extended) |
| listed_as_easiest_option | string | no | Major shapes only: yes or no (no = not listed); yes if the capo chart's 'Capo chart by song key' table lists this shape and fret as one of the easiest options for the sounding key; blank for minor shapes |
| easiest_option_rank | integer | no | Major shapes only: 1-3, the order the option is listed in that table; blank otherwise |

Companion file: `song_key_capo_options.csv`, 36 rows. SHA-256 `29bf4f3b82a8c4054197edbb0033667dd941a4afec5f0682ede86b08ec3bbf82`. Columns: sounding_key (as printed, e.g. C#/Db), sounding_pitch_class (0-11), option_rank (1-3), shape, capo_fret, option_as_published.
