# Status dashboard

Generated at **2026-12-21T15:10:20.550Z**.

## Discovery

| Metric | Value |
| --- | --- |
| Channels discovered | 12882 |
| Streams discovered (unique URLs) | 19053 |
| Duplicate URLs collapsed | 11594 |
| Channels with no metadata in the source | 2300 |

## Validation

A validation result depends on where the probe runs. The GitHub Actions runner sits in the United States and sees different availability than a machine in Brazil. **Numbers from different observation points do not add up.**

| Status | github-us | local-br |
| --- | --- | --- |
| WORKING | 11192 | 2173 |
| UNSTABLE | 634 | 79 |
| OFFLINE | 3838 | 991 |
| TIMEOUT | 382 | 196 |
| GEO_BLOCKED | 19 | 0 |
| AUTH_REQUIRED | 40 | 20 |
| UNSUPPORTED | 725 | 140 |
| UNKNOWN | 0 | 0 |

| Observation point | Last run | Checked | Eligible | Fresh (skipped) |
| --- | --- | --- | --- | --- |

## Status per channel

A channel's status is the best among its streams. `UNKNOWN` dominates because each run checks at most `validation.maxChecksPerRun` streams, and a channel with any stream not yet checked counts as unknown, not as unavailable.

| Status | Channels |
| --- | --- |
| WORKING | 8486 |
| UNSTABLE | 396 |
| OFFLINE | 0 |
| TIMEOUT | 238 |
| GEO_BLOCKED | 0 |
| AUTH_REQUIRED | 0 |
| UNSUPPORTED | 0 |
| UNKNOWN | 3702 |

## Published channels

These are the channels that enter the validated playlists: eligible **and** carrying metadata in the source. A stream with no channel metadata is never published, so it is not counted here — there were 976 such streams in this run, and they appear only in `playlist-all.m3u`.

| Metric | Value |
| --- | --- |
| Channels published in the main playlist | 7906 |
| Of those, status WORKING | 7528 |
| Of those, unstable | 378 |
| Brazilian channels | 304 |
| International channels | 7602 |
| With an alternative stream kept | 2318 |
| With guide coverage | 963 |
| With **verified** Portuguese audio | 59 |
| With **verified** subtitles | 1207 |
| With unreliable subtitle detection (HLS) | 7768 |

### By country group

| Group | Published channels |
| --- | --- |
| OTHER | 4346 |
| LATAM | 1348 |
| US | 1285 |
| BR | 304 |
| ES | 251 |
| UK | 179 |
| INT | 154 |
| PT | 39 |

### By category

| Category | Published channels |
| --- | --- |
| Geral | 2847 |
| Notícias | 839 |
| Entretenimento | 730 |
| Cultura | 701 |
| Música | 589 |
| Filmes | 504 |
| Variedades | 380 |
| Esportes | 342 |
| Infantil | 320 |
| Séries | 308 |
| Documentários | 165 |
| Educação | 116 |
| Animação | 65 |

## Programme guide

| Metric | Value |
| --- | --- |
| Channels requested from the guide | 7906 |
| Channels with a guide | 963 |
| Measured coverage | 12.18% |
| Programmes in the guide | 40588 |
| Horizon | 72 h |
| Channels without a guide | 6943 |

### Per-channel slices

A short guide in JSON, one file per channel, for consumers that do not parse XMLTV. Times are **epoch seconds, UTC**. The index publishes the ready-made file name, so a consumer never has to reproduce any `tvg-id` transformation.

| Metric | Value |
| --- | --- |
| Files | 963 |
| Programmes | 30953 |
| Window | 24 h |
| Total size | 7029.1 KB |
| Largest file | 74.6 KB |
| Index | `https://raw.githubusercontent.com/melocalex/lighteye/main/docs/epg/index.json` |

iptv-org's guide coverage is partial by nature. The number above is the **measured** one, with no rounding up. The full list of channels without a guide is in `data/epg-coverage.json`.

### Guide sources

| Source | Kind | OK | Channels requested | Channels with a guide | Programmes | Note |
| --- | --- | --- | --- | --- | --- | --- |
| mi.tv | grabber | yes | 217 | 200 | 10045 | - |
| meuguia.tv | grabber | yes | 36 | 19 | 431 | - |
| meo.pt | grabber | yes | 53 | 51 | 1749 | - |
| nostv.pt | grabber | yes | 40 | 25 | 628 | - |
| gatotv.com | grabber | yes | 135 | 134 | 4909 | - |
| pluto.tv | grabber | yes | 400 | 388 | 12626 | - |
| kanya-us | published | yes | n/a | 350 | 10200 | - |
| kanya-ke | published | yes | n/a | 0 | 0 | - |

## Playlists

| File | Contents | Channels | Entries | Sections |
| --- | --- | --- | --- | --- |
| `playlist.m3u` | Main (all sections, validated) | 7906 | 7906 | 100 |
| `playlist-br.m3u` | Brazil | 304 | 304 | 13 |
| `playlist-pt.m3u` | Portuguese (PT + Portuguese-speaking) | 359 | 359 | 33 |
| `playlist-movies.m3u` | Movies | 506 | 506 | 10 |
| `playlist-series.m3u` | Series (TV shows) | 349 | 349 | 14 |
| `playlist-sports.m3u` | Sports | 344 | 344 | 9 |
| `playlist-international.m3u` | International (everything outside Brazil) | 7602 | 7602 | 87 |
| `playlist-all.m3u` | Everything, including unverified and unavailable | 12822 | 18974 | 101 |

## Known limitations

- Results from 2 observation points (local-br, github-us) are reported separately and **do not add up**: the same stream can be WORKING at one and GEO_BLOCKED at another.
- 3702 channels have never been checked. The per-run cap is `validation.maxChecksPerRun` = 1200; coverage grows each round.
- Measured guide coverage: 963 of 7906 channels in the main playlist (6943 without a guide). Measured, with no rounding up.
- 9292 channels are served over HLS. ffprobe does not open the subtitle variant playlist, so **absence of a subtitle track does not prove absence of subtitles** on those channels.
- No playlist performs automatic failover. Alternative streams are kept in `data/channels.json`, but switching streams is up to the player: the project neither implements nor has tested failover, so it does not claim one exists.
- Nothing here circumvents DRM, authentication, paywalls or geoblocking. `GEO_BLOCKED` is only a diagnostic label, based on HTTP 451 or explicit text in the response.
- 2300 streams have no channel metadata in the source. They stay out of the validated playlists and appear only in `playlist-all.m3u`, because classifying by channel name would be guessing.
