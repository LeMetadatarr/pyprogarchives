# Quickstart
<!-- agent-hint
covers: browse, search, fetch
source: pyprogarchives/artists.py
generated: no
verify: python ../.github/scripts/check_examples.py
see: api.md
-->

All calls on this page send requests to Prog Archives.

```py
import itertools
import pyprogarchives as pa

bands = pa.get_artists_by_letter("a")
for band in itertools.islice(pa.iter_artists(), 20):
    print(band.display_name)
```

## Search

The library has no call to a search of the site. It reads the lists of the first letter of each word of the query, and keeps the names that hold all words.

```py
pa.search_artists("king crimson", limit=1)
```

## A band page

```py
band = pa.fetch_artist(1)
print(band.name, band.genre, band.country, len(band.albums))
rated = [a for a in band.albums if a.avg_rating]
print(max(rated, key=lambda a: a.avg_rating).title)
print(band.to_dict()["url"])
```

The site lists a name with an article as `BAND, THE`. `display_name` gives `THE BAND`.

---
[← Prev](index.md) · [Home](index.md) · [Next →](api.md)
