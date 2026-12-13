# Status dashboard

Generated at **2026-12-13T21:37:03.649Z**.

## Discovery

| Metric | Value |
| --- | --- |
| Channels discovered | 12762 |
| Streams discovered (unique URLs) | 18933 |
| Duplicate URLs collapsed | 11428 |
| Channels with no metadata in the source | 2310 |

## Validation

A validation result depends on where the probe runs. The GitHub Actions runner sits in the United States and sees different availability than a machine in Brazil. **Numbers from different observation points do not add up.**

| Status | github-us | local-br |
| --- | --- | --- |
| WORKING | 11031 | 2222 |
| UNSTABLE | 560 | 79 |
| OFFLINE | 3930 | 1020 |
| TIMEOUT | 379 | 196 |
| GEO_BLOCKED | 18 | 0 |
| AUTH_REQUIRED | 44 | 20 |
| UNSUPPORTED | 733 | 140 |
| UNKNOWN | 0 | 0 |

| Observation point | Last run | Checked | Eligible | Fresh (skipped) |
| --- | --- | --- | --- | --- |

## Status per channel

A channel's status is the best among its streams. `UNKNOWN` dominates because each run checks at most `validation.maxChecksPerRun` streams, and a channel with any stream not yet checked counts as unknown, not as unavailable.

| Status | Channels |
| --- | --- |
| WORKING | 8360 |
| UNSTABLE | 349 |
| OFFLINE | 0 |
| TIMEOUT | 246 |
| GEO_BLOCKED | 0 |
| AUTH_REQUIRED | 0 |
| UNSUPPORTED | 0 |
| UNKNOWN | 3743 |

## Published channels

These are the channels that enter the validated playlists: eligible **and** carrying metadata in the source. A stream with no channel metadata is never published, so it is not counted here — there were 975 such streams in this run, and they appear only in `playlist-all.m3u`.

| Metric | Value |
| --- | --- |
| Channels published in the main playlist | 7734 |
| Of those, status WORKING | 7403 |
| Of those, unstable | 331 |
| Brazilian channels | 294 |
| International channels | 7440 |
| With an alternative stream kept | 2309 |
| With guide coverage | 919 |
| With **verified** Portuguese audio | 58 |
| With **verified** subtitles | 1206 |
| With unreliable subtitle detection (HLS) | 7595 |

### By country group

| Group | Published channels |
| --- | --- |
| OTHER | 4231 |
| LATAM | 1345 |
| US | 1275 |
| BR | 294 |
| ES | 232 |
| UK | 160 |
| INT | 158 |
| PT | 39 |

### By category

| Category | Published channels |
| --- | --- |
| Geral | 2826 |
| Notícias | 839 |
| Cultura | 705 |
| Entretenimento | 700 |
| Música | 604 |
| Filmes | 459 |
| Variedades | 378 |
| Séries | 302 |
| Infantil | 296 |
| Esportes | 289 |
| Documentários | 156 |
| Educação | 115 |
| Animação | 65 |

## Programme guide

| Metric | Value |
| --- | --- |
| Channels requested from the guide | 7734 |
| Channels with a guide | 919 |
| Measured coverage | 11.88% |
| Programmes in the guide | 32723 |
| Horizon | 72 h |
| Channels without a guide | 6815 |

### Per-channel slices

A short guide in JSON, one file per channel, for consumers that do not parse XMLTV. Times are **epoch seconds, UTC**. The index publishes the ready-made file name, so a consumer never has to reproduce any `tvg-id` transformation.

| Metric | Value |
| --- | --- |
| Files | 919 |
| Programmes | 28718 |
| Window | 24 h |
| Total size | 6661 KB |
| Largest file | 79.3 KB |
| Index | `https://raw.githubusercontent.com/melocalex/lighteye/main/docs/epg/index.json` |

iptv-org's guide coverage is partial by nature. The number above is the **measured** one, with no rounding up. The full list of channels without a guide is in `data/epg-coverage.json`.

### Guide sources

| Source | Kind | OK | Channels requested | Channels with a guide | Programmes | Note |
| --- | --- | --- | --- | --- | --- | --- |
| mi.tv | grabber | yes | 206 | 191 | 8073 | - |
| meuguia.tv | grabber | yes | 33 | 17 | 177 | - |
| meo.pt | grabber | yes | 50 | 50 | 1516 | - |
| nostv.pt | grabber | yes | 37 | 26 | 438 | - |
| gatotv.com | grabber | yes | 121 | 107 | 2611 | - |
| pluto.tv | grabber | yes | 400 | 388 | 12313 | - |
| kanya-us | published | yes | n/a | 332 | 7595 | - |
| kanya-ke | published | yes | n/a | 0 | 0 | - |

## Playlists

| File | Contents | Channels | Entries | Sections |
| --- | --- | --- | --- | --- |
| `playlist.m3u` | Main (all sections, validated) | 7734 | 7734 | 100 |
| `playlist-br.m3u` | Brazil | 294 | 294 | 13 |
| `playlist-pt.m3u` | Portuguese (PT + Portuguese-speaking) | 350 | 350 | 33 |
| `playlist-movies.m3u` | Movies | 461 | 461 | 10 |
| `playlist-series.m3u` | Series (TV shows) | 343 | 343 | 14 |
| `playlist-sports.m3u` | Sports | 291 | 291 | 9 |
| `playlist-international.m3u` | International (everything outside Brazil) | 7440 | 7440 | 87 |
| `playlist-all.m3u` | Everything, including unverified and unavailable | 12698 | 18850 | 101 |

## Known limitations

- Results from 2 observation points (local-br, github-us) are reported separately and **do not add up**: the same stream can be WORKING at one and GEO_BLOCKED at another.
- 3743 channels have never been checked. The per-run cap is `validation.maxChecksPerRun` = 1200; coverage grows each round.
- Measured guide coverage: 919 of 7734 channels in the main playlist (6815 without a guide). Measured, with no rounding up.
- 9018 channels are served over HLS. ffprobe does not open the subtitle variant playlist, so **absence of a subtitle track does not prove absence of subtitles** on those channels.
- No playlist performs automatic failover. Alternative streams are kept in `data/channels.json`, but switching streams is up to the player: the project neither implements nor has tested failover, so it does not claim one exists.
- Nothing here circumvents DRM, authentication, paywalls or geoblocking. `GEO_BLOCKED` is only a diagnostic label, based on HTTP 451 or explicit text in the response.
- 2310 streams have no channel metadata in the source. They stay out of the validated playlists and appear only in `playlist-all.m3u`, because classifying by channel name would be guessing.
