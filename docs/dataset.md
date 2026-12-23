# Dataset
<!-- agent-hint
covers: row functions and JSON Lines
source: pyprogarchives/dataset.py
generated: no
verify: python ../.github/scripts/check_examples.py
see: api.md
-->

`pyprogarchives.dataset` makes flat rows. Both tables have `artist_id`.

| Function | Row for | Columns |
| :--- | :--- | :--- |
| `artist_rows(artists)` | each band of the list | `artist_id`, `name`, `display_name`, `genre`, `country`, `url` |
| `artist_detail_row(detail)` | one band page | `artist_id`, `name`, `genre`, `country`, `bio`, `url`, `n_albums` |
| `album_rows(detail)` | each album of a band | `album_id`, `artist_id`, `artist_name`, `title`, `year`, `avg_rating`, `num_ratings`, `cover`, `url` |

```py
import itertools
import pyprogarchives as pa
from pyprogarchives import dataset

dataset.write_jsonl("bands.jsonl", dataset.build_dataset())

albums = []
for band in itertools.islice(pa.iter_artists(), 100):
    albums.extend(dataset.album_rows(pa.fetch_artist(band.artist_id)))
dataset.write_jsonl("albums.jsonl", albums)
```

`build_dataset(letters=None, *, with_detail=False)` gives band rows. With `with_detail=True`, it reads each band page, one request for each band, without a pause.

`write_jsonl(path, rows)` replaces the file and returns the number of rows. When the run fails, the old file stays.

With the package `datasets`:

```py
from datasets import Dataset

Dataset.from_json("bands.jsonl")
```

---
[← Prev](canonical_ids.md) · [Home](index.md)
