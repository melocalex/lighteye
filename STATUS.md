# Status dashboard

Generated at **2026-12-08T18:22:26.105Z**.

## Discovery

| Metric | Value |
| --- | --- |
| Channels discovered | 12759 |
| Streams discovered (unique URLs) | 19052 |
| Duplicate URLs collapsed | 11458 |
| Channels with no metadata in the source | 2289 |

## Validation

A validation result depends on where the probe runs. The GitHub Actions runner sits in the United States and sees different availability than a machine in Brazil. **Numbers from different observation points do not add up.**

| Status | github-us | local-br |
| --- | --- | --- |
| WORKING | 11204 | 2238 |
| UNSTABLE | 533 | 79 |
| OFFLINE | 3908 | 1026 |
| TIMEOUT | 363 | 196 |
| GEO_BLOCKED | 18 | 0 |
| AUTH_REQUIRED | 44 | 20 |
| UNSUPPORTED | 747 | 140 |
| UNKNOWN | 0 | 0 |

| Observation point | Last run | Checked | Eligible | Fresh (skipped) |
| --- | --- | --- | --- | --- |

## Status per channel

A channel's status is the best among its streams. `UNKNOWN` dominates because each run checks at most `validation.maxChecksPerRun` streams, and a channel with any stream not yet checked counts as unknown, not as unavailable.

| Status | Channels |
| --- | --- |
| WORKING | 8423 |
| UNSTABLE | 313 |
| OFFLINE | 0 |
| TIMEOUT | 237 |
| GEO_BLOCKED | 0 |
| AUTH_REQUIRED | 0 |
| UNSUPPORTED | 0 |
| UNKNOWN | 3724 |

## Published channels

These are the channels that enter the validated playlists: eligible **and** carrying metadata in the source. A stream with no channel metadata is never published, so it is not counted here — there were 956 such streams in this run, and they appear only in `playlist-all.m3u`.

| Metric | Value |
| --- | --- |
| Channels published in the main playlist | 7780 |
| Of those, status WORKING | 7485 |
| Of those, unstable | 295 |
| Brazilian channels | 297 |
| International channels | 7483 |
| With an alternative stream kept | 2375 |
| With guide coverage | 924 |
| With **verified** Portuguese audio | 58 |
| With **verified** subtitles | 1210 |
| With unreliable subtitle detection (HLS) | 7635 |

### By country group

| Group | Published channels |
| --- | --- |
| OTHER | 4308 |
| LATAM | 1330 |
| US | 1270 |
| BR | 297 |
| ES | 224 |
| UK | 158 |
| INT | 154 |
| PT | 39 |

### By category

| Category | Published channels |
| --- | --- |
| Geral | 2844 |
| Notícias | 838 |
| Cultura | 701 |
| Entretenimento | 698 |
| Música | 604 |
| Filmes | 471 |
| Variedades | 384 |
| Infantil | 307 |
| Séries | 300 |
| Esportes | 292 |
| Documentários | 159 |
| Educação | 119 |
| Animação | 63 |

## Programme guide

| Metric | Value |
| --- | --- |
| Channels requested from the guide | 7780 |
| Channels with a guide | 924 |
| Measured coverage | 11.88% |
| Programmes in the guide | 36638 |
| Horizon | 72 h |
| Channels without a guide | 6856 |

### Per-channel slices

A short guide in JSON, one file per channel, for consumers that do not parse XMLTV. Times are **epoch seconds, UTC**. The index publishes the ready-made file name, so a consumer never has to reproduce any `tvg-id` transformation.

| Metric | Value |
| --- | --- |
| Files | 924 |
| Programmes | 29742 |
| Window | 24 h |
| Total size | 6798.8 KB |
| Largest file | 87.9 KB |
| Index | `https://raw.githubusercontent.com/melocalex/lighteye/main/docs/epg/index.json` |

iptv-org's guide coverage is partial by nature. The number above is the **measured** one, with no rounding up. The full list of channels without a guide is in `data/epg-coverage.json`.

### Guide sources

| Source | Kind | OK | Channels requested | Channels with a guide | Programmes | Note |
| --- | --- | --- | --- | --- | --- | --- |
| mi.tv | grabber | yes | 212 | 197 | 9356 | - |
| meuguia.tv | grabber | yes | 33 | 0 | 0 | - |
| meo.pt | grabber | yes | 50 | 50 | 1666 | - |
| nostv.pt | grabber | yes | 36 | 20 | 426 | - |
| gatotv.com | grabber | yes | 124 | 123 | 4208 | - |
| pluto.tv | grabber | yes | 400 | 388 | 12475 | - |
| kanya-us | published | yes | n/a | 329 | 8507 | - |
| kanya-ke | published | yes | n/a | 0 | 0 | - |

## Playlists

| File | Contents | Channels | Entries | Sections |
| --- | --- | --- | --- | --- |
| `playlist.m3u` | Main (all sections, validated) | 7780 | 7780 | 100 |
| `playlist-br.m3u` | Brazil | 297 | 297 | 13 |
| `playlist-pt.m3u` | Portuguese (PT + Portuguese-speaking) | 353 | 353 | 33 |
| `playlist-movies.m3u` | Movies | 473 | 473 | 10 |
| `playlist-series.m3u` | Series (TV shows) | 341 | 341 | 14 |
| `playlist-sports.m3u` | Sports | 294 | 294 | 9 |
| `playlist-international.m3u` | International (everything outside Brazil) | 7483 | 7483 | 87 |
| `playlist-all.m3u` | Everything, including unverified and unavailable | 12697 | 18971 | 101 |

## Known limitations

- Results from 2 observation points (local-br, github-us) are reported separately and **do not add up**: the same stream can be WORKING at one and GEO_BLOCKED at another.
- 3724 channels have never been checked. The per-run cap is `validation.maxChecksPerRun` = 1200; coverage grows each round.
- Measured guide coverage: 924 of 7780 channels in the main playlist (6856 without a guide). Measured, with no rounding up.
- 8972 channels are served over HLS. ffprobe does not open the subtitle variant playlist, so **absence of a subtitle track does not prove absence of subtitles** on those channels.
- No playlist performs automatic failover. Alternative streams are kept in `data/channels.json`, but switching streams is up to the player: the project neither implements nor has tested failover, so it does not claim one exists.
- Nothing here circumvents DRM, authentication, paywalls or geoblocking. `GEO_BLOCKED` is only a diagnostic label, based on HTTP 451 or explicit text in the response.
- 2289 streams have no channel metadata in the source. They stay out of the validated playlists and appear only in `playlist-all.m3u`, because classifying by channel name would be guessing.
