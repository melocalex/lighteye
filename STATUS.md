# Status dashboard

Generated at **2026-12-10T22:42:49.090Z**.

## Discovery

| Metric | Value |
| --- | --- |
| Channels discovered | 12708 |
| Streams discovered (unique URLs) | 18916 |
| Duplicate URLs collapsed | 11403 |
| Channels with no metadata in the source | 2289 |

## Validation

A validation result depends on where the probe runs. The GitHub Actions runner sits in the United States and sees different availability than a machine in Brazil. **Numbers from different observation points do not add up.**

| Status | github-us | local-br |
| --- | --- | --- |
| WORKING | 11051 | 2226 |
| UNSTABLE | 568 | 79 |
| OFFLINE | 3908 | 1025 |
| TIMEOUT | 366 | 196 |
| GEO_BLOCKED | 18 | 0 |
| AUTH_REQUIRED | 45 | 20 |
| UNSUPPORTED | 726 | 140 |
| UNKNOWN | 0 | 0 |

| Observation point | Last run | Checked | Eligible | Fresh (skipped) |
| --- | --- | --- | --- | --- |

## Status per channel

A channel's status is the best among its streams. `UNKNOWN` dominates because each run checks at most `validation.maxChecksPerRun` streams, and a channel with any stream not yet checked counts as unknown, not as unavailable.

| Status | Channels |
| --- | --- |
| WORKING | 8341 |
| UNSTABLE | 331 |
| OFFLINE | 0 |
| TIMEOUT | 234 |
| GEO_BLOCKED | 0 |
| AUTH_REQUIRED | 0 |
| UNSUPPORTED | 0 |
| UNKNOWN | 3741 |

## Published channels

These are the channels that enter the validated playlists: eligible **and** carrying metadata in the source. A stream with no channel metadata is never published, so it is not counted here — there were 956 such streams in this run, and they appear only in `playlist-all.m3u`.

| Metric | Value |
| --- | --- |
| Channels published in the main playlist | 7716 |
| Of those, status WORKING | 7403 |
| Of those, unstable | 313 |
| Brazilian channels | 298 |
| International channels | 7418 |
| With an alternative stream kept | 2332 |
| With guide coverage | 918 |
| With **verified** Portuguese audio | 58 |
| With **verified** subtitles | 1210 |
| With unreliable subtitle detection (HLS) | 7574 |

### By country group

| Group | Published channels |
| --- | --- |
| OTHER | 4243 |
| LATAM | 1329 |
| US | 1269 |
| BR | 298 |
| ES | 224 |
| INT | 157 |
| UK | 157 |
| PT | 39 |

### By category

| Category | Published channels |
| --- | --- |
| Geral | 2827 |
| Notícias | 837 |
| Entretenimento | 699 |
| Cultura | 698 |
| Música | 600 |
| Filmes | 463 |
| Variedades | 373 |
| Séries | 301 |
| Esportes | 292 |
| Infantil | 290 |
| Documentários | 157 |
| Educação | 116 |
| Animação | 63 |

## Programme guide

| Metric | Value |
| --- | --- |
| Channels requested from the guide | 7716 |
| Channels with a guide | 918 |
| Measured coverage | 11.9% |
| Programmes in the guide | 33301 |
| Horizon | 72 h |
| Channels without a guide | 6798 |

### Per-channel slices

A short guide in JSON, one file per channel, for consumers that do not parse XMLTV. Times are **epoch seconds, UTC**. The index publishes the ready-made file name, so a consumer never has to reproduce any `tvg-id` transformation.

| Metric | Value |
| --- | --- |
| Files | 918 |
| Programmes | 29800 |
| Window | 24 h |
| Total size | 6744.6 KB |
| Largest file | 77.4 KB |
| Index | `https://raw.githubusercontent.com/melocalex/lighteye/main/docs/epg/index.json` |

iptv-org's guide coverage is partial by nature. The number above is the **measured** one, with no rounding up. The full list of channels without a guide is in `data/epg-coverage.json`.

### Guide sources

| Source | Kind | OK | Channels requested | Channels with a guide | Programmes | Note |
| --- | --- | --- | --- | --- | --- | --- |
| mi.tv | grabber | yes | 209 | 194 | 7962 | - |
| meuguia.tv | grabber | yes | 33 | 18 | 470 | - |
| meo.pt | grabber | yes | 50 | 49 | 1446 | - |
| nostv.pt | grabber | yes | 36 | 19 | 324 | - |
| gatotv.com | grabber | yes | 123 | 122 | 3637 | - |
| pluto.tv | grabber | yes | 400 | 388 | 12313 | - |
| kanya-us | published | yes | n/a | 328 | 7149 | - |
| kanya-ke | published | yes | n/a | 0 | 0 | - |

## Playlists

| File | Contents | Channels | Entries | Sections |
| --- | --- | --- | --- | --- |
| `playlist.m3u` | Main (all sections, validated) | 7716 | 7716 | 100 |
| `playlist-br.m3u` | Brazil | 298 | 298 | 13 |
| `playlist-pt.m3u` | Portuguese (PT + Portuguese-speaking) | 354 | 354 | 33 |
| `playlist-movies.m3u` | Movies | 465 | 465 | 10 |
| `playlist-series.m3u` | Series (TV shows) | 342 | 342 | 14 |
| `playlist-sports.m3u` | Sports | 294 | 294 | 9 |
| `playlist-international.m3u` | International (everything outside Brazil) | 7418 | 7418 | 87 |
| `playlist-all.m3u` | Everything, including unverified and unavailable | 12647 | 18836 | 101 |

## Known limitations

- Results from 2 observation points (local-br, github-us) are reported separately and **do not add up**: the same stream can be WORKING at one and GEO_BLOCKED at another.
- 3741 channels have never been checked. The per-run cap is `validation.maxChecksPerRun` = 1200; coverage grows each round.
- Measured guide coverage: 918 of 7716 channels in the main playlist (6798 without a guide). Measured, with no rounding up.
- 8934 channels are served over HLS. ffprobe does not open the subtitle variant playlist, so **absence of a subtitle track does not prove absence of subtitles** on those channels.
- No playlist performs automatic failover. Alternative streams are kept in `data/channels.json`, but switching streams is up to the player: the project neither implements nor has tested failover, so it does not claim one exists.
- Nothing here circumvents DRM, authentication, paywalls or geoblocking. `GEO_BLOCKED` is only a diagnostic label, based on HTTP 451 or explicit text in the response.
- 2289 streams have no channel metadata in the source. They stay out of the validated playlists and appear only in `playlist-all.m3u`, because classifying by channel name would be guessing.
