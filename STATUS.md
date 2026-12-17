# Status dashboard

Generated at **2026-12-17T13:04:13.772Z**.

## Discovery

| Metric | Value |
| --- | --- |
| Channels discovered | 12841 |
| Streams discovered (unique URLs) | 19080 |
| Duplicate URLs collapsed | 11532 |
| Channels with no metadata in the source | 2309 |

## Validation

A validation result depends on where the probe runs. The GitHub Actions runner sits in the United States and sees different availability than a machine in Brazil. **Numbers from different observation points do not add up.**

| Status | github-us | local-br |
| --- | --- | --- |
| WORKING | 11079 | 2220 |
| UNSTABLE | 612 | 79 |
| OFFLINE | 3974 | 1012 |
| TIMEOUT | 391 | 196 |
| GEO_BLOCKED | 18 | 0 |
| AUTH_REQUIRED | 45 | 20 |
| UNSUPPORTED | 727 | 140 |
| UNKNOWN | 0 | 0 |

| Observation point | Last run | Checked | Eligible | Fresh (skipped) |
| --- | --- | --- | --- | --- |

## Status per channel

A channel's status is the best among its streams. `UNKNOWN` dominates because each run checks at most `validation.maxChecksPerRun` streams, and a channel with any stream not yet checked counts as unknown, not as unavailable.

| Status | Channels |
| --- | --- |
| WORKING | 8389 |
| UNSTABLE | 376 |
| OFFLINE | 0 |
| TIMEOUT | 251 |
| GEO_BLOCKED | 0 |
| AUTH_REQUIRED | 0 |
| UNSUPPORTED | 0 |
| UNKNOWN | 3764 |

## Published channels

These are the channels that enter the validated playlists: eligible **and** carrying metadata in the source. A stream with no channel metadata is never published, so it is not counted here — there were 976 such streams in this run, and they appear only in `playlist-all.m3u`.

| Metric | Value |
| --- | --- |
| Channels published in the main playlist | 7789 |
| Of those, status WORKING | 7431 |
| Of those, unstable | 358 |
| Brazilian channels | 324 |
| International channels | 7465 |
| With an alternative stream kept | 2312 |
| With guide coverage | 940 |
| With **verified** Portuguese audio | 82 |
| With **verified** subtitles | 1203 |
| With unreliable subtitle detection (HLS) | 7646 |

### By country group

| Group | Published channels |
| --- | --- |
| OTHER | 4254 |
| LATAM | 1347 |
| US | 1263 |
| BR | 324 |
| ES | 232 |
| UK | 179 |
| INT | 153 |
| PT | 37 |

### By category

| Category | Published channels |
| --- | --- |
| Geral | 2824 |
| Notícias | 835 |
| Entretenimento | 710 |
| Cultura | 695 |
| Música | 597 |
| Filmes | 482 |
| Variedades | 378 |
| Esportes | 314 |
| Infantil | 305 |
| Séries | 305 |
| Documentários | 164 |
| Educação | 115 |
| Animação | 65 |

## Programme guide

| Metric | Value |
| --- | --- |
| Channels requested from the guide | 7789 |
| Channels with a guide | 940 |
| Measured coverage | 12.07% |
| Programmes in the guide | 40988 |
| Horizon | 72 h |
| Channels without a guide | 6849 |

### Per-channel slices

A short guide in JSON, one file per channel, for consumers that do not parse XMLTV. Times are **epoch seconds, UTC**. The index publishes the ready-made file name, so a consumer never has to reproduce any `tvg-id` transformation.

| Metric | Value |
| --- | --- |
| Files | 940 |
| Programmes | 30670 |
| Window | 24 h |
| Total size | 6962.2 KB |
| Largest file | 78.7 KB |
| Index | `https://raw.githubusercontent.com/melocalex/lighteye/main/docs/epg/index.json` |

iptv-org's guide coverage is partial by nature. The number above is the **measured** one, with no rounding up. The full list of channels without a guide is in `data/epg-coverage.json`.

### Guide sources

| Source | Kind | OK | Channels requested | Channels with a guide | Programmes | Note |
| --- | --- | --- | --- | --- | --- | --- |
| mi.tv | grabber | yes | 225 | 209 | 11096 | - |
| meuguia.tv | grabber | yes | 46 | 27 | 605 | - |
| meo.pt | grabber | yes | 52 | 50 | 1994 | - |
| nostv.pt | grabber | yes | 40 | 23 | 546 | - |
| gatotv.com | grabber | yes | 121 | 120 | 4665 | - |
| pluto.tv | grabber | yes | 400 | 388 | 12106 | - |
| kanya-us | published | yes | n/a | 330 | 9976 | - |
| kanya-ke | published | yes | n/a | 0 | 0 | - |

## Playlists

| File | Contents | Channels | Entries | Sections |
| --- | --- | --- | --- | --- |
| `playlist.m3u` | Main (all sections, validated) | 7789 | 7789 | 100 |
| `playlist-br.m3u` | Brazil | 324 | 324 | 13 |
| `playlist-pt.m3u` | Portuguese (PT + Portuguese-speaking) | 378 | 378 | 34 |
| `playlist-movies.m3u` | Movies | 484 | 484 | 10 |
| `playlist-series.m3u` | Series (TV shows) | 348 | 348 | 15 |
| `playlist-sports.m3u` | Sports | 316 | 316 | 9 |
| `playlist-international.m3u` | International (everything outside Brazil) | 7465 | 7465 | 87 |
| `playlist-all.m3u` | Everything, including unverified and unavailable | 12780 | 18999 | 101 |

## Known limitations

- Results from 2 observation points (local-br, github-us) are reported separately and **do not add up**: the same stream can be WORKING at one and GEO_BLOCKED at another.
- 3764 channels have never been checked. The per-run cap is `validation.maxChecksPerRun` = 1200; coverage grows each round.
- Measured guide coverage: 940 of 7789 channels in the main playlist (6849 without a guide). Measured, with no rounding up.
- 9161 channels are served over HLS. ffprobe does not open the subtitle variant playlist, so **absence of a subtitle track does not prove absence of subtitles** on those channels.
- No playlist performs automatic failover. Alternative streams are kept in `data/channels.json`, but switching streams is up to the player: the project neither implements nor has tested failover, so it does not claim one exists.
- Nothing here circumvents DRM, authentication, paywalls or geoblocking. `GEO_BLOCKED` is only a diagnostic label, based on HTTP 451 or explicit text in the response.
- 2309 streams have no channel metadata in the source. They stay out of the validated playlists and appear only in `playlist-all.m3u`, because classifying by channel name would be guessing.
