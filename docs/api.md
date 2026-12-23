# Reference
<!-- agent-hint
covers: functions, client, models, errors
source: pyprogarchives/artists.py, pyprogarchives/types.py, pyprogarchives/parse.py
generated: no
verify: python ../.github/scripts/check_examples.py
see: advanced.md
-->

## Functions

All take `transport=` by name.

| Call | Result |
| :--- | :--- |
| `get_artists_by_letter(letter)` | bands of `a` to `z`, or `0` for digits and symbols |
| `iter_artists(letters=None)` | the whole list, one letter at a time |
| `get_all_artists(letters=None)` | the same as a list |
| `search_artists(query, limit=None)` | exact and partial name matches first |
| `fetch_artist(artist_id)` | `ArtistDetail` |

`ProgArchives` has these five as methods with one [transport](advanced.md).

## Models

| Model | Fields |
| :--- | :--- |
| `Artist` | `artist_id`, `name`, `genre`, `country` |
| `ArtistDetail` | `artist_id`, `name`, `genre`, `country`, `bio`, `albums` |
| `Album` | `album_id`, `title`, `year`, `avg_rating`, `num_ratings`, `cover`, `artist_id`, `artist_name` |

All have `site_id`, `url`, `to_dict()` and `to_external_ids_dict()`. `Artist` and `ArtistDetail` have `display_name`. `avg_rating` is from 0 to 5, rounded to two decimals. `bio` is the full text without its heading.

## Errors

| Case | Error |
| :--- | :--- |
| `get_artists_by_letter` with another letter | `ValueError` |
| The site answers that the page is not found | `ArtistNotFound` |
| The reply is not the page that was asked | `UnexpectedPageError` |
| A Cloudflare check page with a success status. With status 403 or 503, the HTTP error comes first | `RuntimeError` |
| An HTTP error status, or no connection | the error of the HTTP library |

---
[← Prev](quickstart.md) · [Home](index.md) · [Next →](advanced.md)
