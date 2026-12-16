# Status dashboard

Generated at **2026-12-16T02:25:59.942Z**.

## Discovery

| Metric | Value |
| --- | --- |
| Channels discovered | 12860 |
| Streams discovered (unique URLs) | 19105 |
| Duplicate URLs collapsed | 11548 |
| Channels with no metadata in the source | 2310 |

## Validation

A validation result depends on where the probe runs. The GitHub Actions runner sits in the United States and sees different availability than a machine in Brazil. **Numbers from different observation points do not add up.**

| Status | github-us | local-br |
| --- | --- | --- |
| WORKING | 11124 | 2222 |
| UNSTABLE | 592 | 79 |
| OFFLINE | 3957 | 1020 |
| TIMEOUT | 389 | 196 |
| GEO_BLOCKED | 18 | 0 |
| AUTH_REQUIRED | 44 | 20 |
| UNSUPPORTED | 741 | 140 |
| UNKNOWN | 0 | 0 |

| Observation point | Last run | Checked | Eligible | Fresh (skipped) |
| --- | --- | --- | --- | --- |

## Status per channel

A channel's status is the best among its streams. `UNKNOWN` dominates because each run checks at most `validation.maxChecksPerRun` streams, and a channel with any stream not yet checked counts as unknown, not as unavailable.

| Status | Channels |
| --- | --- |
| WORKING | 8416 |
| UNSTABLE | 369 |
| OFFLINE | 0 |
| TIMEOUT | 250 |
| GEO_BLOCKED | 0 |
| AUTH_REQUIRED | 0 |
| UNSUPPORTED | 0 |
| UNKNOWN | 3760 |

## Published channels

These are the channels that enter the validated playlists: eligible **and** carrying metadata in the source. A stream with no channel metadata is never published, so it is not counted here — there were 975 such streams in this run, and they appear only in `playlist-all.m3u`.

| Metric | Value |
| --- | --- |
| Channels published in the main playlist | 7810 |
| Of those, status WORKING | 7459 |
| Of those, unstable | 351 |
| Brazilian channels | 320 |
| International channels | 7490 |
| With an alternative stream kept | 2327 |
| With guide coverage | 941 |
| With **verified** Portuguese audio | 78 |
| With **verified** subtitles | 1204 |
| With unreliable subtitle detection (HLS) | 7665 |

### By country group

| Group | Published channels |
| --- | --- |
| OTHER | 4281 |
| LATAM | 1348 |
| US | 1270 |
| BR | 320 |
| ES | 232 |
| UK | 166 |
| INT | 154 |
| PT | 39 |

### By category

| Category | Published channels |
| --- | --- |
| Geral | 2840 |
| Notícias | 839 |
| Entretenimento | 707 |
| Cultura | 692 |
| Música | 607 |
| Filmes | 477 |
| Variedades | 383 |
| Esportes | 308 |
| Séries | 307 |
| Infantil | 306 |
| Documentários | 164 |
| Educação | 115 |
| Animação | 65 |

## Programme guide

| Metric | Value |
| --- | --- |
| Channels requested from the guide | 7810 |
| Channels with a guide | 941 |
| Measured coverage | 12.05% |
| Programmes in the guide | 40255 |
| Horizon | 72 h |
| Channels without a guide | 6869 |

### Per-channel slices

A short guide in JSON, one file per channel, for consumers that do not parse XMLTV. Times are **epoch seconds, UTC**. The index publishes the ready-made file name, so a consumer never has to reproduce any `tvg-id` transformation.

| Metric | Value |
| --- | --- |
| Files | 941 |
| Programmes | 27935 |
| Window | 24 h |
| Total size | 6454 KB |
| Largest file | 77.1 KB |
| Index | `https://raw.githubusercontent.com/melocalex/lighteye/main/docs/epg/index.json` |

iptv-org's guide coverage is partial by nature. The number above is the **measured** one, with no rounding up. The full list of channels without a guide is in `data/epg-coverage.json`.

### Guide sources

| Source | Kind | OK | Channels requested | Channels with a guide | Programmes | Note |
| --- | --- | --- | --- | --- | --- | --- |
| mi.tv | grabber | yes | 223 | 207 | 13049 | - |
| meuguia.tv | grabber | yes | 46 | 42 | 1069 | - |
| meo.pt | grabber | yes | 53 | 52 | 2660 | - |
| nostv.pt | grabber | yes | 42 | 28 | 824 | - |
| gatotv.com | grabber | yes | 120 | 115 | 4052 | - |
| pluto.tv | grabber | yes | 400 | 388 | 12401 | - |
| kanya-us | published | yes | n/a | 321 | 6200 | - |
| kanya-ke | published | yes | n/a | 0 | 0 | - |

## Playlists

| File | Contents | Channels | Entries | Sections |
| --- | --- | --- | --- | --- |
| `playlist.m3u` | Main (all sections, validated) | 7810 | 7810 | 100 |
| `playlist-br.m3u` | Brazil | 320 | 320 | 13 |
| `playlist-pt.m3u` | Portuguese (PT + Portuguese-speaking) | 378 | 378 | 35 |
| `playlist-movies.m3u` | Movies | 479 | 479 | 10 |
| `playlist-series.m3u` | Series (TV shows) | 350 | 350 | 15 |
| `playlist-sports.m3u` | Sports | 310 | 310 | 9 |
| `playlist-international.m3u` | International (everything outside Brazil) | 7490 | 7490 | 87 |
| `playlist-all.m3u` | Everything, including unverified and unavailable | 12795 | 19020 | 101 |

## Known limitations

- Results from 2 observation points (local-br, github-us) are reported separately and **do not add up**: the same stream can be WORKING at one and GEO_BLOCKED at another.
- 3760 channels have never been checked. The per-run cap is `validation.maxChecksPerRun` = 1200; coverage grows each round.
- Measured guide coverage: 941 of 7810 channels in the main playlist (6869 without a guide). Measured, with no rounding up.
- 9114 channels are served over HLS. ffprobe does not open the subtitle variant playlist, so **absence of a subtitle track does not prove absence of subtitles** on those channels.
- No playlist performs automatic failover. Alternative streams are kept in `data/channels.json`, but switching streams is up to the player: the project neither implements nor has tested failover, so it does not claim one exists.
- Nothing here circumvents DRM, authentication, paywalls or geoblocking. `GEO_BLOCKED` is only a diagnostic label, based on HTTP 451 or explicit text in the response.
- 2310 streams have no channel metadata in the source. They stay out of the validated playlists and appear only in `playlist-all.m3u`, because classifying by channel name would be guessing.
