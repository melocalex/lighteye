# Status dashboard

Generated at **2026-12-28T16:39:40.149Z**.

## Discovery

| Metric | Value |
| --- | --- |
| Channels discovered | 12435 |
| Streams discovered (unique URLs) | 18248 |
| Duplicate URLs collapsed | 11124 |
| Channels with no metadata in the source | 2282 |

## Validation

A validation result depends on where the probe runs. The GitHub Actions runner sits in the United States and sees different availability than a machine in Brazil. **Numbers from different observation points do not add up.**

| Status | github-us | local-br |
| --- | --- | --- |
| WORKING | 10601 | 2153 |
| UNSTABLE | 727 | 79 |
| OFFLINE | 3543 | 922 |
| TIMEOUT | 403 | 194 |
| GEO_BLOCKED | 19 | 0 |
| AUTH_REQUIRED | 39 | 20 |
| UNSUPPORTED | 722 | 134 |
| UNKNOWN | 0 | 0 |

| Observation point | Last run | Checked | Eligible | Fresh (skipped) |
| --- | --- | --- | --- | --- |

## Status per channel

A channel's status is the best among its streams. `UNKNOWN` dominates because each run checks at most `validation.maxChecksPerRun` streams, and a channel with any stream not yet checked counts as unknown, not as unavailable.

| Status | Channels |
| --- | --- |
| WORKING | 8111 |
| UNSTABLE | 451 |
| OFFLINE | 0 |
| TIMEOUT | 236 |
| GEO_BLOCKED | 0 |
| AUTH_REQUIRED | 0 |
| UNSUPPORTED | 0 |
| UNKNOWN | 3580 |

## Published channels

These are the channels that enter the validated playlists: eligible **and** carrying metadata in the source. A stream with no channel metadata is never published, so it is not counted here — there were 978 such streams in this run, and they appear only in `playlist-all.m3u`.

| Metric | Value |
| --- | --- |
| Channels published in the main playlist | 7584 |
| Of those, status WORKING | 7151 |
| Of those, unstable | 433 |
| Brazilian channels | 285 |
| International channels | 7299 |
| With an alternative stream kept | 2210 |
| With guide coverage | 930 |
| With **verified** Portuguese audio | 46 |
| With **verified** subtitles | 1187 |
| With unreliable subtitle detection (HLS) | 7458 |

### By country group

| Group | Published channels |
| --- | --- |
| OTHER | 4099 |
| LATAM | 1333 |
| US | 1260 |
| BR | 285 |
| ES | 235 |
| UK | 171 |
| INT | 163 |
| PT | 38 |

### By category

| Category | Published channels |
| --- | --- |
| Geral | 2759 |
| Notícias | 821 |
| Entretenimento | 702 |
| Cultura | 700 |
| Música | 581 |
| Filmes | 462 |
| Variedades | 367 |
| Infantil | 298 |
| Séries | 296 |
| Esportes | 266 |
| Documentários | 155 |
| Educação | 116 |
| Animação | 61 |

## Programme guide

| Metric | Value |
| --- | --- |
| Channels requested from the guide | 7584 |
| Channels with a guide | 930 |
| Measured coverage | 12.26% |
| Programmes in the guide | 36720 |
| Horizon | 72 h |
| Channels without a guide | 6654 |

### Per-channel slices

A short guide in JSON, one file per channel, for consumers that do not parse XMLTV. Times are **epoch seconds, UTC**. The index publishes the ready-made file name, so a consumer never has to reproduce any `tvg-id` transformation.

| Metric | Value |
| --- | --- |
| Files | 930 |
| Programmes | 29202 |
| Window | 24 h |
| Total size | 6745.4 KB |
| Largest file | 73.8 KB |
| Index | `https://raw.githubusercontent.com/melocalex/lighteye/main/docs/epg/index.json` |

iptv-org's guide coverage is partial by nature. The number above is the **measured** one, with no rounding up. The full list of channels without a guide is in `data/epg-coverage.json`.

### Guide sources

| Source | Kind | OK | Channels requested | Channels with a guide | Programmes | Note |
| --- | --- | --- | --- | --- | --- | --- |
| mi.tv | grabber | yes | 211 | 195 | 9361 | - |
| meuguia.tv | grabber | yes | 30 | 19 | 354 | - |
| meo.pt | grabber | yes | 49 | 47 | 1541 | - |
| nostv.pt | grabber | yes | 34 | 21 | 369 | - |
| gatotv.com | grabber | yes | 132 | 112 | 3462 | - |
| pluto.tv | grabber | yes | 400 | 387 | 12429 | - |
| kanya-us | published | yes | n/a | 338 | 9204 | - |
| kanya-ke | published | yes | n/a | 0 | 0 | - |

## Playlists

| File | Contents | Channels | Entries | Sections |
| --- | --- | --- | --- | --- |
| `playlist.m3u` | Main (all sections, validated) | 7584 | 7584 | 100 |
| `playlist-br.m3u` | Brazil | 285 | 285 | 13 |
| `playlist-pt.m3u` | Portuguese (PT + Portuguese-speaking) | 337 | 337 | 30 |
| `playlist-movies.m3u` | Movies | 464 | 464 | 10 |
| `playlist-series.m3u` | Series (TV shows) | 335 | 335 | 15 |
| `playlist-sports.m3u` | Sports | 269 | 269 | 9 |
| `playlist-international.m3u` | International (everything outside Brazil) | 7299 | 7299 | 87 |
| `playlist-all.m3u` | Everything, including unverified and unavailable | 12378 | 18175 | 100 |

## Known limitations

- Results from 2 observation points (local-br, github-us) are reported separately and **do not add up**: the same stream can be WORKING at one and GEO_BLOCKED at another.
- 3580 channels have never been checked. The per-run cap is `validation.maxChecksPerRun` = 1200; coverage grows each round.
- Measured guide coverage: 930 of 7584 channels in the main playlist (6654 without a guide). Measured, with no rounding up.
- 9013 channels are served over HLS. ffprobe does not open the subtitle variant playlist, so **absence of a subtitle track does not prove absence of subtitles** on those channels.
- No playlist performs automatic failover. Alternative streams are kept in `data/channels.json`, but switching streams is up to the player: the project neither implements nor has tested failover, so it does not claim one exists.
- Nothing here circumvents DRM, authentication, paywalls or geoblocking. `GEO_BLOCKED` is only a diagnostic label, based on HTTP 451 or explicit text in the response.
- 2282 streams have no channel metadata in the source. They stay out of the validated playlists and appear only in `playlist-all.m3u`, because classifying by channel name would be guessing.
