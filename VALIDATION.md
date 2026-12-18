# Validation: Worship Chord Voicing & Capo Equivalence Dataset v1.0.0
Checked Dec 17, 2026 (evening, CT) by Sandy Music Lab. Script: `validate.py`; raw results: `validation.json` (kept with the build files). Sources: live pages saved Dec 17, 2026 ~6:40 PM CT: /guitar-capo-guitar-chords-capo-calculator-best-guitar-capos/, /best-key-for-congregational-singing/, /hymns-on-guitar/ (all HTTP 200).

## Integrity
| Check | Result |
|---|---|
| File | data.csv, 2922 bytes, UTF-8 without BOM: yes, LF line endings: yes, SHA-256 0c50b1c5e9799f75607f469901c0b75d1df789d7a22578b23b5dc529bb3a24de |
| Rows | 84 data rows (+ header) = 7 shapes x 12 capo positions (frets 0-11) |
| Columns | 10 |
| Ragged rows | 0 |
| Unexpected empty cells | 0 (blank easiest-option cells on minor-shape rows and non-listed rows are expected) |
| Leading/trailing whitespace | 0 |
| Duplicate rows | 0 |
| Duplicate primary keys | 0 |
| Shapes covering all 12 keys exactly once | yes |

## Source agreement
| Check | Result |
|---|---|
| Sounding chord equals the published capo chart (7 shapes x frets 0-7) | 56 cells checked, mismatches: 0 |
| Every option in the "Capo chart by song key" table sounds in that key and is flagged easiest | 36 options checked, mismatches: 0; rows flagged easiest: 36 |
| Congregational key capo tables on /best-key-for-congregational-singing/ | 18 checked, mismatches: 0 |
| Album key to congregation-friendly key capo options on the same page | 20 checked, mismatches: 0 |
| Hymnal key capo table on /hymns-on-guitar/ | 12 checked, mismatches: 0 |
| song_key_capo_options.csv options sound in their key | 36 rows, wrong: 0 |

## Music checks
| Check | Result |
|---|---|
| Chord tones form the correct major/minor triad of the sounding root; chord name matches pitch class; semitones = capo fret | errors: 0 |

## License and citation
LICENSE is CC BY 4.0. CITATION.cff parses as YAML. The Zenodo DOI will be added to CITATION.cff and README after the Zenodo upload.
