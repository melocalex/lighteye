# Status dashboard

Generated at **2026-12-25T13:50:39.579Z**.

## Discovery

| Metric | Value |
| --- | --- |
| Channels discovered | 12775 |
| Streams discovered (unique URLs) | 18735 |
| Duplicate URLs collapsed | 11484 |
| Channels with no metadata in the source | 2279 |

## Validation

A validation result depends on where the probe runs. The GitHub Actions runner sits in the United States and sees different availability than a machine in Brazil. **Numbers from different observation points do not add up.**

| Status | github-us | local-br |
| --- | --- | --- |
| WORKING | 11104 | 2160 |
| UNSTABLE | 702 | 79 |
| OFFLINE | 3570 | 945 |
| TIMEOUT | 380 | 195 |
| GEO_BLOCKED | 19 | 0 |
| AUTH_REQUIRED | 36 | 20 |
| UNSUPPORTED | 725 | 137 |
| UNKNOWN | 0 | 0 |

| Observation point | Last run | Checked | Eligible | Fresh (skipped) |
| --- | --- | --- | --- | --- |

## Status per channel

A channel's status is the best among its streams. `UNKNOWN` dominates because each run checks at most `validation.maxChecksPerRun` streams, and a channel with any stream not yet checked counts as unknown, not as unavailable.

| Status | Channels |
| --- | --- |
| WORKING | 8455 |
| UNSTABLE | 433 |
| OFFLINE | 0 |
| TIMEOUT | 235 |
| GEO_BLOCKED | 0 |
| AUTH_REQUIRED | 0 |
| UNSUPPORTED | 0 |
| UNKNOWN | 3594 |

## Published channels

These are the channels that enter the validated playlists: eligible **and** carrying metadata in the source. A stream with no channel metadata is never published, so it is not counted here — there were 975 such streams in this run, and they appear only in `playlist-all.m3u`.

| Metric | Value |
| --- | --- |
| Channels published in the main playlist | 7913 |
| Of those, status WORKING | 7498 |
| Of those, unstable | 415 |
| Brazilian channels | 289 |
| International channels | 7624 |
| With an alternative stream kept | 2287 |
| With guide coverage | 974 |
| With **verified** Portuguese audio | 49 |
| With **verified** subtitles | 1198 |
| With unreliable subtitle detection (HLS) | 7778 |

### By country group

| Group | Published channels |
| --- | --- |
| OTHER | 4351 |
| LATAM | 1338 |
| US | 1298 |
| BR | 289 |
| ES | 262 |
| UK | 180 |
| INT | 156 |
| PT | 39 |

### By category

| Category | Published channels |
| --- | --- |
| Geral | 2837 |
| Notícias | 834 |
| Entretenimento | 736 |
| Cultura | 706 |
| Música | 583 |
| Filmes | 501 |
| Variedades | 382 |
| Esportes | 352 |
| Infantil | 329 |
| Séries | 307 |
| Documentários | 164 |
| Educação | 117 |
| Animação | 65 |

## Programme guide

| Metric | Value |
| --- | --- |
| Channels requested from the guide | 7913 |
| Channels with a guide | 974 |
| Measured coverage | 12.31% |
| Programmes in the guide | 39806 |
| Horizon | 72 h |
| Channels without a guide | 6939 |

### Per-channel slices

A short guide in JSON, one file per channel, for consumers that do not parse XMLTV. Times are **epoch seconds, UTC**. The index publishes the ready-made file name, so a consumer never has to reproduce any `tvg-id` transformation.

| Metric | Value |
| --- | --- |
| Files | 974 |
| Programmes | 30251 |
| Window | 24 h |
| Total size | 6864.3 KB |
| Largest file | 72.5 KB |
| Index | `https://raw.githubusercontent.com/melocalex/lighteye/main/docs/epg/index.json` |

iptv-org's guide coverage is partial by nature. The number above is the **measured** one, with no rounding up. The full list of channels without a guide is in `data/epg-coverage.json`.

### Guide sources

| Source | Kind | OK | Channels requested | Channels with a guide | Programmes | Note |
| --- | --- | --- | --- | --- | --- | --- |
| mi.tv | grabber | yes | 218 | 201 | 9852 | - |
| meuguia.tv | grabber | yes | 32 | 16 | 232 | - |
| meo.pt | grabber | yes | 52 | 50 | 1695 | - |
| nostv.pt | grabber | yes | 39 | 23 | 431 | - |
| gatotv.com | grabber | yes | 148 | 144 | 4913 | - |
| pluto.tv | grabber | yes | 400 | 387 | 12342 | - |
| kanya-us | published | yes | n/a | 356 | 10341 | - |
| kanya-ke | published | yes | n/a | 0 | 0 | - |

## Playlists

| File | Contents | Channels | Entries | Sections |
| --- | --- | --- | --- | --- |
| `playlist.m3u` | Main (all sections, validated) | 7913 | 7913 | 100 |
| `playlist-br.m3u` | Brazil | 289 | 289 | 13 |
| `playlist-pt.m3u` | Portuguese (PT + Portuguese-speaking) | 345 | 345 | 33 |
| `playlist-movies.m3u` | Movies | 504 | 504 | 11 |
| `playlist-series.m3u` | Series (TV shows) | 348 | 348 | 14 |
| `playlist-sports.m3u` | Sports | 354 | 354 | 9 |
| `playlist-international.m3u` | International (everything outside Brazil) | 7624 | 7624 | 87 |
| `playlist-all.m3u` | Everything, including unverified and unavailable | 12717 | 18659 | 101 |

## Known limitations

- Results from 2 observation points (local-br, github-us) are reported separately and **do not add up**: the same stream can be WORKING at one and GEO_BLOCKED at another.
- 3594 channels have never been checked. The per-run cap is `validation.maxChecksPerRun` = 1200; coverage grows each round.
- Measured guide coverage: 974 of 7913 channels in the main playlist (6939 without a guide). Measured, with no rounding up.
- 9296 channels are served over HLS. ffprobe does not open the subtitle variant playlist, so **absence of a subtitle track does not prove absence of subtitles** on those channels.
- No playlist performs automatic failover. Alternative streams are kept in `data/channels.json`, but switching streams is up to the player: the project neither implements nor has tested failover, so it does not claim one exists.
- Nothing here circumvents DRM, authentication, paywalls or geoblocking. `GEO_BLOCKED` is only a diagnostic label, based on HTTP 451 or explicit text in the response.
- 2279 streams have no channel metadata in the source. They stay out of the validated playlists and appear only in `playlist-all.m3u`, because classifying by channel name would be guessing.
