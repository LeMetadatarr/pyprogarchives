# Ids
<!-- agent-hint
covers: site_id and external ids
source: pyprogarchives/types.py
generated: no
verify: python ../.github/scripts/check_examples.py
see: api.md
-->

The site gives each band and album a number.

| Model | `site_id` | Keys of `to_external_ids_dict()` |
| :--- | :--- | :--- |
| `Artist`, `ArtistDetail` | band number | `progarchives_artist`, `progarchives_url` |
| `Album` | album number | `progarchives_album`, `progarchives_url` |

```python
from pyprogarchives import Album

print(Album(album_id=12, title="Made up").to_external_ids_dict())
```

```text
{'progarchives_album': '12', 'progarchives_url': 'https://www.progarchives.com/album.asp?id=12'}
```

Two records with the same `progarchives_artist` are the same band.

---
[← Prev](advanced.md) · [Home](index.md) · [Next →](dataset.md)
