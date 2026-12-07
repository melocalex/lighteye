# Status dashboard

Generated at **2026-12-07T19:18:03.731Z**.

## Discovery

| Metric | Value |
| --- | --- |
| Channels discovered | 12892 |
| Streams discovered (unique URLs) | 19374 |
| Duplicate URLs collapsed | 11608 |
| Channels with no metadata in the source | 2292 |

## Validation

A validation result depends on where the probe runs. The GitHub Actions runner sits in the United States and sees different availability than a machine in Brazil. **Numbers from different observation points do not add up.**

| Status | github-us | local-br |
| --- | --- | --- |
| WORKING | 11342 | 2268 |
| UNSTABLE | 518 | 79 |
| OFFLINE | 4092 | 1026 |
| TIMEOUT | 363 | 196 |
| GEO_BLOCKED | 18 | 0 |
| AUTH_REQUIRED | 40 | 20 |
| UNSUPPORTED | 749 | 140 |
| UNKNOWN | 0 | 0 |

| Observation point | Last run | Checked | Eligible | Fresh (skipped) |
| --- | --- | --- | --- | --- |

## Status per channel

A channel's status is the best among its streams. `UNKNOWN` dominates because each run checks at most `validation.maxChecksPerRun` streams, and a channel with any stream not yet checked counts as unknown, not as unavailable.

| Status | Channels |
| --- | --- |
| WORKING | 8488 |
| UNSTABLE | 303 |
| OFFLINE | 0 |
| TIMEOUT | 237 |
| GEO_BLOCKED | 0 |
| AUTH_REQUIRED | 0 |
| UNSUPPORTED | 0 |
| UNKNOWN | 3794 |

## Published channels

These are the channels that enter the validated playlists: eligible **and** carrying metadata in the source. A stream with no channel metadata is never published, so it is not counted here — there were 957 such streams in this run, and they appear only in `playlist-all.m3u`.

| Metric | Value |
| --- | --- |
| Channels published in the main playlist | 7834 |
| Of those, status WORKING | 7549 |
| Of those, unstable | 285 |
| Brazilian channels | 294 |
| International channels | 7540 |
| With an alternative stream kept | 2423 |
| With guide coverage | 925 |
| With **verified** Portuguese audio | 57 |
| With **verified** subtitles | 1238 |
| With unreliable subtitle detection (HLS) | 7681 |

### By country group

| Group | Published channels |
| --- | --- |
| OTHER | 4372 |
| LATAM | 1327 |
| US | 1272 |
| BR | 294 |
| ES | 220 |
| UK | 157 |
| INT | 153 |
| PT | 39 |

### By category

| Category | Published channels |
| --- | --- |
| Geral | 2858 |
| Notícias | 837 |
| Cultura | 708 |
| Entretenimento | 700 |
| Música | 608 |
| Filmes | 478 |
| Variedades | 388 |
| Infantil | 308 |
| Esportes | 302 |
| Séries | 301 |
| Documentários | 163 |
| Educação | 119 |
| Animação | 64 |

## Programme guide

| Metric | Value |
| --- | --- |
| Channels requested from the guide | 7834 |
| Channels with a guide | 925 |
| Measured coverage | 11.81% |
| Programmes in the guide | 35799 |
| Horizon | 72 h |
| Channels without a guide | 6909 |

### Per-channel slices

A short guide in JSON, one file per channel, for consumers that do not parse XMLTV. Times are **epoch seconds, UTC**. The index publishes the ready-made file name, so a consumer never has to reproduce any `tvg-id` transformation.

| Metric | Value |
| --- | --- |
| Files | 925 |
| Programmes | 29597 |
| Window | 24 h |
| Total size | 6763.6 KB |
| Largest file | 72.2 KB |
| Index | `https://raw.githubusercontent.com/melocalex/lighteye/main/docs/epg/index.json` |

iptv-org's guide coverage is partial by nature. The number above is the **measured** one, with no rounding up. The full list of channels without a guide is in `data/epg-coverage.json`.

### Guide sources

| Source | Kind | OK | Channels requested | Channels with a guide | Programmes | Note |
| --- | --- | --- | --- | --- | --- | --- |
| mi.tv | grabber | yes | 212 | 197 | 9026 | - |
| meuguia.tv | grabber | yes | 33 | 0 | 0 | - |
| meo.pt | grabber | yes | 50 | 50 | 1592 | - |
| nostv.pt | grabber | yes | 36 | 24 | 520 | - |
| gatotv.com | grabber | yes | 125 | 124 | 4020 | - |
| pluto.tv | grabber | yes | 400 | 388 | 12433 | - |
| kanya-us | published | yes | n/a | 329 | 8208 | - |
| kanya-ke | published | yes | n/a | 0 | 0 | - |

## Playlists

| File | Contents | Channels | Entries | Sections |
| --- | --- | --- | --- | --- |
| `playlist.m3u` | Main (all sections, validated) | 7834 | 7834 | 100 |
| `playlist-br.m3u` | Brazil | 294 | 294 | 13 |
| `playlist-pt.m3u` | Portuguese (PT + Portuguese-speaking) | 350 | 350 | 33 |
| `playlist-movies.m3u` | Movies | 480 | 480 | 10 |
| `playlist-series.m3u` | Series (TV shows) | 342 | 342 | 14 |
| `playlist-sports.m3u` | Sports | 304 | 304 | 9 |
| `playlist-international.m3u` | International (everything outside Brazil) | 7540 | 7540 | 87 |
| `playlist-all.m3u` | Everything, including unverified and unavailable | 12822 | 19279 | 101 |

## Known limitations

- Results from 2 observation points (local-br, github-us) are reported separately and **do not add up**: the same stream can be WORKING at one and GEO_BLOCKED at another.
- 3794 channels have never been checked. The per-run cap is `validation.maxChecksPerRun` = 1200; coverage grows each round.
- Measured guide coverage: 925 of 7834 channels in the main playlist (6909 without a guide). Measured, with no rounding up.
- 9108 channels are served over HLS. ffprobe does not open the subtitle variant playlist, so **absence of a subtitle track does not prove absence of subtitles** on those channels.
- No playlist performs automatic failover. Alternative streams are kept in `data/channels.json`, but switching streams is up to the player: the project neither implements nor has tested failover, so it does not claim one exists.
- Nothing here circumvents DRM, authentication, paywalls or geoblocking. `GEO_BLOCKED` is only a diagnostic label, based on HTTP 451 or explicit text in the response.
- 2292 streams have no channel metadata in the source. They stay out of the validated playlists and appear only in `playlist-all.m3u`, because classifying by channel name would be guessing.
