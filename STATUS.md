# Status dashboard

Generated at **2026-12-27T13:15:59.639Z**.

## Discovery

| Metric | Value |
| --- | --- |
| Channels discovered | 12741 |
| Streams discovered (unique URLs) | 18686 |
| Duplicate URLs collapsed | 11463 |
| Channels with no metadata in the source | 2277 |

## Validation

A validation result depends on where the probe runs. The GitHub Actions runner sits in the United States and sees different availability than a machine in Brazil. **Numbers from different observation points do not add up.**

| Status | github-us | local-br |
| --- | --- | --- |
| WORKING | 11067 | 2154 |
| UNSTABLE | 718 | 79 |
| OFFLINE | 3528 | 923 |
| TIMEOUT | 394 | 194 |
| GEO_BLOCKED | 19 | 0 |
| AUTH_REQUIRED | 35 | 20 |
| UNSUPPORTED | 726 | 134 |
| UNKNOWN | 0 | 0 |

| Observation point | Last run | Checked | Eligible | Fresh (skipped) |
| --- | --- | --- | --- | --- |

## Status per channel

A channel's status is the best among its streams. `UNKNOWN` dominates because each run checks at most `validation.maxChecksPerRun` streams, and a channel with any stream not yet checked counts as unknown, not as unavailable.

| Status | Channels |
| --- | --- |
| WORKING | 8441 |
| UNSTABLE | 435 |
| OFFLINE | 0 |
| TIMEOUT | 242 |
| GEO_BLOCKED | 0 |
| AUTH_REQUIRED | 0 |
| UNSUPPORTED | 0 |
| UNKNOWN | 3563 |

## Published channels

These are the channels that enter the validated playlists: eligible **and** carrying metadata in the source. A stream with no channel metadata is never published, so it is not counted here — there were 973 such streams in this run, and they appear only in `playlist-all.m3u`.

| Metric | Value |
| --- | --- |
| Channels published in the main playlist | 7903 |
| Of those, status WORKING | 7486 |
| Of those, unstable | 417 |
| Brazilian channels | 286 |
| International channels | 7617 |
| With an alternative stream kept | 2286 |
| With guide coverage | 969 |
| With **verified** Portuguese audio | 47 |
| With **verified** subtitles | 1196 |
| With unreliable subtitle detection (HLS) | 7780 |

### By country group

| Group | Published channels |
| --- | --- |
| OTHER | 4351 |
| LATAM | 1336 |
| US | 1295 |
| BR | 286 |
| ES | 263 |
| UK | 179 |
| INT | 155 |
| PT | 38 |

### By category

| Category | Published channels |
| --- | --- |
| Geral | 2829 |
| Notícias | 833 |
| Entretenimento | 735 |
| Cultura | 707 |
| Música | 587 |
| Filmes | 502 |
| Variedades | 380 |
| Esportes | 353 |
| Infantil | 325 |
| Séries | 309 |
| Documentários | 164 |
| Educação | 117 |
| Animação | 62 |

## Programme guide

| Metric | Value |
| --- | --- |
| Channels requested from the guide | 7903 |
| Channels with a guide | 969 |
| Measured coverage | 12.26% |
| Programmes in the guide | 40949 |
| Horizon | 72 h |
| Channels without a guide | 6934 |

### Per-channel slices

A short guide in JSON, one file per channel, for consumers that do not parse XMLTV. Times are **epoch seconds, UTC**. The index publishes the ready-made file name, so a consumer never has to reproduce any `tvg-id` transformation.

| Metric | Value |
| --- | --- |
| Files | 969 |
| Programmes | 29978 |
| Window | 24 h |
| Total size | 6839.5 KB |
| Largest file | 72.7 KB |
| Index | `https://raw.githubusercontent.com/melocalex/lighteye/main/docs/epg/index.json` |

iptv-org's guide coverage is partial by nature. The number above is the **measured** one, with no rounding up. The full list of channels without a guide is in `data/epg-coverage.json`.

### Guide sources

| Source | Kind | OK | Channels requested | Channels with a guide | Programmes | Note |
| --- | --- | --- | --- | --- | --- | --- |
| mi.tv | grabber | yes | 214 | 197 | 9793 | - |
| meuguia.tv | grabber | yes | 31 | 17 | 364 | - |
| meo.pt | grabber | yes | 52 | 50 | 1744 | - |
| nostv.pt | grabber | yes | 39 | 25 | 430 | - |
| gatotv.com | grabber | yes | 146 | 142 | 5212 | - |
| pluto.tv | grabber | yes | 400 | 387 | 12637 | - |
| kanya-us | published | yes | n/a | 356 | 10769 | - |
| kanya-ke | published | yes | n/a | 0 | 0 | - |

## Playlists

| File | Contents | Channels | Entries | Sections |
| --- | --- | --- | --- | --- |
| `playlist.m3u` | Main (all sections, validated) | 7903 | 7903 | 100 |
| `playlist-br.m3u` | Brazil | 286 | 286 | 13 |
| `playlist-pt.m3u` | Portuguese (PT + Portuguese-speaking) | 340 | 340 | 32 |
| `playlist-movies.m3u` | Movies | 505 | 505 | 11 |
| `playlist-series.m3u` | Series (TV shows) | 351 | 351 | 15 |
| `playlist-sports.m3u` | Sports | 356 | 356 | 9 |
| `playlist-international.m3u` | International (everything outside Brazil) | 7617 | 7617 | 87 |
| `playlist-all.m3u` | Everything, including unverified and unavailable | 12681 | 18608 | 100 |

## Known limitations

- Results from 2 observation points (local-br, github-us) are reported separately and **do not add up**: the same stream can be WORKING at one and GEO_BLOCKED at another.
- 3563 channels have never been checked. The per-run cap is `validation.maxChecksPerRun` = 1200; coverage grows each round.
- Measured guide coverage: 969 of 7903 channels in the main playlist (6934 without a guide). Measured, with no rounding up.
- 9314 channels are served over HLS. ffprobe does not open the subtitle variant playlist, so **absence of a subtitle track does not prove absence of subtitles** on those channels.
- No playlist performs automatic failover. Alternative streams are kept in `data/channels.json`, but switching streams is up to the player: the project neither implements nor has tested failover, so it does not claim one exists.
- Nothing here circumvents DRM, authentication, paywalls or geoblocking. `GEO_BLOCKED` is only a diagnostic label, based on HTTP 451 or explicit text in the response.
- 2277 streams have no channel metadata in the source. They stay out of the validated playlists and appear only in `playlist-all.m3u`, because classifying by channel name would be guessing.
