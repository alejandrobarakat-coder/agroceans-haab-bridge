# HAAB to AgroCeans

Python 3 command-line adapter. It reads a public HAAB GeoJSON export and prepares English draft data for AgroCeans. It keeps the source UUID, source URL and photograph references. Coordinates and raw descriptions are excluded from the draft.

Source API: https://www.adoptaunaplaya.com/api/reportes/?format=json

```bash
python3 haab_bridge.py haab.geojson --limit 1
python3 haab_bridge.py haab.geojson --limit 100 --locations locations.json
```

Reports are ordered by activity date, newest first, then source UUID. Locations may be supplied as a JSON object mapping source UUIDs to verified place names. Drafts without a verified location are flagged. Volunteer counts are extracted when the source text explicitly identifies them using a supported pattern.

Each run is independent. This prototype produces draft JSON with photo references. Production publication, persistent batch tracking, media download and Stamp issuance require the AgroCeans integration. The public HAAB URL above belongs to Adopta una Playa. This package is a client, with no hosted API of its own.

The draft byline is Alejandro Barakat | AgroCeans. Each draft also credits SEMARNAT / Adopta una Playa.

Pass `--translator /absolute/path/to/translator` to include an English narrative. The executable receives one UTF-8 JSON document on standard input, including `source_narrative`, `target_language` and `instruction`, and must return English plain text on standard output. The adapter places the verified numeric fields separately. If translation is unavailable or fails, the draft is flagged for review.


## Verified publications

The first report and a two-report batch were published in English under Alejandro Barakat’s AgroCeans profile, with attribution to SEMARNAT’s Adopta una Playa program.

| Report | Participants | Waste collected | Photos |
| --- | ---: | ---: | ---: |
| [Playa Payucán](https://matrix.theagrostore.com/index.php?r=post%2Fpost%2Fview&id=1200) | 47 | 700 kg | 3 |
| [Playa Ixpalbarco](https://matrix.theagrostore.com/index.php?r=post%2Fpost%2Fview&id=1201) | 26 | 235.6 kg | 4 |
| [Manglares de Puerto Morelos](https://matrix.theagrostore.com/index.php?r=post%2Fpost%2Fview&id=1202) | 52 | 135 kg | 5 |

The test used prepared English drafts and the existing AgroCeans publisher. Each note retains the location, date, participants and total weight where documented, credits SEMARNAT at the start and end, and links to the original report. Coordinates, times and per-material weights are omitted. Automatic translation and scheduled imports remain separate integration work.
