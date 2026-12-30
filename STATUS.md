# Status dashboard

Generated at **2026-12-30T14:20:01.318Z**.

## Discovery

| Metric | Value |
| --- | --- |
| Channels discovered | 12486 |
| Streams discovered (unique URLs) | 18367 |
| Duplicate URLs collapsed | 11201 |
| Channels with no metadata in the source | 2274 |

## Validation

A validation result depends on where the probe runs. The GitHub Actions runner sits in the United States and sees different availability than a machine in Brazil. **Numbers from different observation points do not add up.**

| Status | github-us | local-br |
| --- | --- | --- |
| WORKING | 10397 | 2147 |
| UNSTABLE | 758 | 79 |
| OFFLINE | 3791 | 919 |
| TIMEOUT | 416 | 192 |
| GEO_BLOCKED | 19 | 0 |
| AUTH_REQUIRED | 41 | 20 |
| UNSUPPORTED | 761 | 133 |
| UNKNOWN | 0 | 0 |

| Observation point | Last run | Checked | Eligible | Fresh (skipped) |
| --- | --- | --- | --- | --- |

## Status per channel

A channel's status is the best among its streams. `UNKNOWN` dominates because each run checks at most `validation.maxChecksPerRun` streams, and a channel with any stream not yet checked counts as unknown, not as unavailable.

| Status | Channels |
| --- | --- |
| WORKING | 8073 |
| UNSTABLE | 471 |
| OFFLINE | 0 |
| TIMEOUT | 246 |
| GEO_BLOCKED | 0 |
| AUTH_REQUIRED | 0 |
| UNSUPPORTED | 0 |
| UNKNOWN | 3639 |

## Published channels

These are the channels that enter the validated playlists: eligible **and** carrying metadata in the source. A stream with no channel metadata is never published, so it is not counted here — there were 970 such streams in this run, and they appear only in `playlist-all.m3u`.

| Metric | Value |
| --- | --- |
| Channels published in the main playlist | 7574 |
| Of those, status WORKING | 7121 |
| Of those, unstable | 453 |
| Brazilian channels | 288 |
| International channels | 7286 |
| With an alternative stream kept | 2234 |
| With guide coverage | 918 |
| With **verified** Portuguese audio | 49 |
| With **verified** subtitles | 1168 |
| With unreliable subtitle detection (HLS) | 7453 |

### By country group

| Group | Published channels |
| --- | --- |
| OTHER | 4077 |
| LATAM | 1337 |
| US | 1242 |
| BR | 288 |
| ES | 232 |
| UK | 192 |
| INT | 167 |
| PT | 39 |

### By category

| Category | Published channels |
| --- | --- |
| Geral | 2768 |
| Notícias | 814 |
| Cultura | 713 |
| Entretenimento | 698 |
| Música | 581 |
| Filmes | 457 |
| Variedades | 366 |
| Infantil | 295 |
| Séries | 289 |
| Esportes | 264 |
| Documentários | 153 |
| Educação | 115 |
| Animação | 61 |

## Programme guide

| Metric | Value |
| --- | --- |
| Channels requested from the guide | 7574 |
| Channels with a guide | 918 |
| Measured coverage | 12.12% |
| Programmes in the guide | 39129 |
| Horizon | 72 h |
| Channels without a guide | 6656 |

### Per-channel slices

A short guide in JSON, one file per channel, for consumers that do not parse XMLTV. Times are **epoch seconds, UTC**. The index publishes the ready-made file name, so a consumer never has to reproduce any `tvg-id` transformation.

| Metric | Value |
| --- | --- |
| Files | 918 |
| Programmes | 29543 |
| Window | 24 h |
| Total size | 6742.4 KB |
| Largest file | 80.4 KB |
| Index | `https://raw.githubusercontent.com/melocalex/lighteye/main/docs/epg/index.json` |

iptv-org's guide coverage is partial by nature. The number above is the **measured** one, with no rounding up. The full list of channels without a guide is in `data/epg-coverage.json`.

### Guide sources

| Source | Kind | OK | Channels requested | Channels with a guide | Programmes | Note |
| --- | --- | --- | --- | --- | --- | --- |
| mi.tv | grabber | yes | 218 | 202 | 10107 | - |
| meuguia.tv | grabber | yes | 32 | 18 | 178 | - |
| meo.pt | grabber | yes | 48 | 47 | 1642 | - |
| nostv.pt | grabber | yes | 34 | 22 | 435 | - |
| gatotv.com | grabber | yes | 140 | 136 | 4962 | - |
| pluto.tv | grabber | yes | 400 | 387 | 12507 | - |
| kanya-us | published | yes | n/a | 324 | 9298 | - |
| kanya-ke | published | yes | n/a | 0 | 0 | - |

## Playlists

| File | Contents | Channels | Entries | Sections |
| --- | --- | --- | --- | --- |
| `playlist.m3u` | Main (all sections, validated) | 7574 | 7574 | 100 |
| `playlist-br.m3u` | Brazil | 288 | 288 | 13 |
| `playlist-pt.m3u` | Portuguese (PT + Portuguese-speaking) | 342 | 342 | 31 |
| `playlist-movies.m3u` | Movies | 459 | 459 | 10 |
| `playlist-series.m3u` | Series (TV shows) | 326 | 326 | 15 |
| `playlist-sports.m3u` | Sports | 267 | 267 | 9 |
| `playlist-international.m3u` | International (everything outside Brazil) | 7286 | 7286 | 87 |
| `playlist-all.m3u` | Everything, including unverified and unavailable | 12429 | 18300 | 100 |

## Known limitations

- Results from 2 observation points (local-br, github-us) are reported separately and **do not add up**: the same stream can be WORKING at one and GEO_BLOCKED at another.
- 3639 channels have never been checked. The per-run cap is `validation.maxChecksPerRun` = 1200; coverage grows each round.
- Measured guide coverage: 918 of 7574 channels in the main playlist (6656 without a guide). Measured, with no rounding up.
- 9033 channels are served over HLS. ffprobe does not open the subtitle variant playlist, so **absence of a subtitle track does not prove absence of subtitles** on those channels.
- No playlist performs automatic failover. Alternative streams are kept in `data/channels.json`, but switching streams is up to the player: the project neither implements nor has tested failover, so it does not claim one exists.
- Nothing here circumvents DRM, authentication, paywalls or geoblocking. `GEO_BLOCKED` is only a diagnostic label, based on HTTP 451 or explicit text in the response.
- 2274 streams have no channel metadata in the source. They stay out of the validated playlists and appear only in `playlist-all.m3u`, because classifying by channel name would be guessing.
