---
name: discogs
description: >-
  Search and look up music using the Discogs API: artists, albums, specific
  pressings, tracklists, credits, labels, and discographies. Use for Discogs
  searches, IDs, URLs, and release identification.
---

# Discogs API

Use `https://api.discogs.com` for JSON requests. Documentation:
<https://www.discogs.com/developers>.
This skill focuses on reading the music database. It does not imply
permission to change collections, wantlists, listings, or database entries.

## Authentication and requests

- Read `DISCOGS_API_KEY` from the environment and send it as
  `Authorization: Discogs token=<value>`. Treat it as a personal access
  token. Never print it, put it in a URL, or write it into tracked files.
- Search requires authentication. If the variable is missing, explain
  that searches need it; public entity lookups can work without it.
- A consumer key alone is different from a personal token. On 401, stop
  and explain the credential mismatch or invalid token rather than
  repeatedly retrying or requesting that the user paste the secret.
- Send an identifying User-Agent, e.g. `AgentSkillsDiscogs/1.0`.
- URL-encode query parameters, including catalog numbers and barcodes.
- Send credentials only to `https://api.discogs.com`. Do not forward
  authentication to image hosts, website URLs, or redirects.

Ruby's standard library is sufficient. This example searches for albums;
change the path and parameters for other GET endpoints:

```ruby
require 'net/http'
require 'json'

token = ENV.fetch('DISCOGS_API_KEY')
abort 'DISCOGS_API_KEY is empty' if token.empty?
uri = URI('https://api.discogs.com/database/search')
uri.query = URI.encode_www_form(
  artist: 'Massive Attack', release_title: 'Mezzanine',
  type: 'master', page: 1, per_page: 5
)
request = Net::HTTP::Get.new(uri)
request['User-Agent'] = 'AgentSkillsDiscogs/1.0'
request['Authorization'] = "Discogs token=#{token}"
response = Net::HTTP.start(
  uri.host, uri.port, use_ssl: true,
  open_timeout: 10, read_timeout: 30
) { |http| http.request(request) }
abort "Discogs HTTP #{response.code}" unless
  response.is_a?(Net::HTTPSuccess)
puts JSON.pretty_generate(JSON.parse(response.body))
```

## Choose the entity

- **Master** groups editions of the same release. Use it for an album
  overview and to find its versions. `main_release` is a representative
  edition, not a guarantee of an original pressing or earliest date.
- **Release** is a specific edition: format, country, label, catalog
  number, identifiers, and credits. Use it for pressing identification.
  Some releases have no master.
- **Artist** and **label** IDs occupy separate namespaces, as do release
  and master IDs. Keep the type with every ID.
- Website links such as `/release/249504-title`, `/master/96559-title`,
  `/artist/123-name`, and `/label/456-name` give the type and numeric ID.
  Translate them to the plural API endpoint instead of scraping HTML.

## Search and look up

All paths below are GET requests relative to the API base URL.

| Need | Path | Parameters or response |
| --- | --- | --- |
| Search | `/database/search` | `results` and `pagination` |
| Release details | `/releases/{id}` | Tracklist, credits, identifiers |
| Master details | `/masters/{id}` | Overview and `main_release` |
| Editions | `/masters/{id}/versions` | `versions` and `pagination` |
| Artist details | `/artists/{id}` | Profile, aliases, members, URLs |
| Discography | `/artists/{id}/releases` | `releases` and `pagination` |
| Label details | `/labels/{id}` | Profile, parent label, sublabels |
| Label catalog | `/labels/{id}/releases` | `releases` and `pagination` |

Search accepts `q` and `type` (`release`, `master`, `artist`, `label`).
For precise music matching, use `artist`, `release_title`, `track`,
`label`, `catno`, `barcode`, `year`, `country`, `format`, `genre`, or
`style` as appropriate. Keep barcode values as strings. Start with a
few discriminating fields; relax constraints if there are no results.
Use `type=master` for album discovery and `type=release` for editions.
Track search finds releases containing matching tracks, not standalone
recording entities.

Fetch details after choosing a candidate: search summaries omit fields
and do not establish a definitive match. Match artist, title, format,
country, label, catalog number, barcode, and date as available. Artist
suffixes such as `(2)` distinguish different artists; preserve their IDs.
For ambiguous matches, show candidates and what distinguishes them.

## Common workflows

- Album lookup: search artist and title with `type=master`, fetch the
  master, then fetch `main_release` if detailed credits are needed.
- Specific pressing: search with `type=release` plus catalog number or
  barcode; compare full release identifiers, formats, country, dates,
  and notes. A barcode alone may match multiple editions. Matrix/runout
  text in `identifiers` can distinguish pressings.
- Discography: search `type=artist`, verify the artist profile, then
  fetch `/artists/{id}/releases` with `sort=year&sort_order=asc`.
  Results may mix masters, releases, and roles; preserve these distinctions
  and avoid presenting every appearance as an album by the artist.
- Tracklists and credits: fetch a release. Preserve `position`, headings,
  and nested `sub_tracks`; durations may be blank. Credits may appear in
  release-level or track-level `extraartists` and track-range fields.

## Pagination, limits, and errors

Paginated lists use `page` (starting at 1) and `per_page` (up to 100).
Read `pagination.pages` and `pagination.urls.next`; fetch more only as
needed. State when results are partial. For deep searches, narrow the
query rather than assuming every reported result is retrievable.

Pace sequential requests using `X-Discogs-Ratelimit`,
`X-Discogs-Ratelimit-Used`, and `X-Discogs-Ratelimit-Remaining`.
Documented baseline limits are 60 requests/minute authenticated and 25
unauthenticated; server headers take precedence. On 429, honor
`Retry-After` if present, otherwise wait 60 seconds. Retry at most twice.
For transient network or 5xx errors, use at most two delayed retries.
Do not retry 401/403 blindly. For 404, verify entity type and ID.

## Present results

Include the Discogs website link, entity type and ID, and the metadata
relevant to the question. Prefer returned `uri` for entity links;
search `uri` may be relative to `https://www.discogs.com`.
Distinguish master year from an edition's release date and missing data
from confirmed absence. Mark uncertain pressing matches explicitly.
