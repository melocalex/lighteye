# Status dashboard

Generated at **2026-12-22T14:04:30.493Z**.

## Discovery

| Metric | Value |
| --- | --- |
| Channels discovered | 12885 |
| Streams discovered (unique URLs) | 19075 |
| Duplicate URLs collapsed | 11597 |
| Channels with no metadata in the source | 2300 |

## Validation

A validation result depends on where the probe runs. The GitHub Actions runner sits in the United States and sees different availability than a machine in Brazil. **Numbers from different observation points do not add up.**

| Status | github-us | local-br |
| --- | --- | --- |
| WORKING | 11158 | 2173 |
| UNSTABLE | 662 | 79 |
| OFFLINE | 3864 | 991 |
| TIMEOUT | 386 | 196 |
| GEO_BLOCKED | 19 | 0 |
| AUTH_REQUIRED | 36 | 20 |
| UNSUPPORTED | 728 | 140 |
| UNKNOWN | 0 | 0 |

| Observation point | Last run | Checked | Eligible | Fresh (skipped) |
| --- | --- | --- | --- | --- |

## Status per channel

A channel's status is the best among its streams. `UNKNOWN` dominates because each run checks at most `validation.maxChecksPerRun` streams, and a channel with any stream not yet checked counts as unknown, not as unavailable.

| Status | Channels |
| --- | --- |
| WORKING | 8462 |
| UNSTABLE | 413 |
| OFFLINE | 0 |
| TIMEOUT | 234 |
| GEO_BLOCKED | 0 |
| AUTH_REQUIRED | 0 |
| UNSUPPORTED | 0 |
| UNKNOWN | 3717 |

## Published channels

These are the channels that enter the validated playlists: eligible **and** carrying metadata in the source. A stream with no channel metadata is never published, so it is not counted here — there were 976 such streams in this run, and they appear only in `playlist-all.m3u`.

| Metric | Value |
| --- | --- |
| Channels published in the main playlist | 7899 |
| Of those, status WORKING | 7504 |
| Of those, unstable | 395 |
| Brazilian channels | 305 |
| International channels | 7594 |
| With an alternative stream kept | 2325 |
| With guide coverage | 967 |
| With **verified** Portuguese audio | 59 |
| With **verified** subtitles | 1203 |
| With unreliable subtitle detection (HLS) | 7769 |

### By country group

| Group | Published channels |
| --- | --- |
| OTHER | 4335 |
| LATAM | 1351 |
| US | 1285 |
| BR | 305 |
| ES | 252 |
| UK | 179 |
| INT | 153 |
| PT | 39 |

### By category

| Category | Published channels |
| --- | --- |
| Geral | 2843 |
| Notícias | 838 |
| Entretenimento | 728 |
| Cultura | 705 |
| Música | 588 |
| Filmes | 501 |
| Variedades | 379 |
| Esportes | 341 |
| Infantil | 324 |
| Séries | 306 |
| Documentários | 165 |
| Educação | 116 |
| Animação | 65 |

## Programme guide

| Metric | Value |
| --- | --- |
| Channels requested from the guide | 7899 |
| Channels with a guide | 967 |
| Measured coverage | 12.24% |
| Programmes in the guide | 40127 |
| Horizon | 72 h |
| Channels without a guide | 6932 |

### Per-channel slices

A short guide in JSON, one file per channel, for consumers that do not parse XMLTV. Times are **epoch seconds, UTC**. The index publishes the ready-made file name, so a consumer never has to reproduce any `tvg-id` transformation.

| Metric | Value |
| --- | --- |
| Files | 967 |
| Programmes | 30389 |
| Window | 24 h |
| Total size | 6973 KB |
| Largest file | 89.6 KB |
| Index | `https://raw.githubusercontent.com/melocalex/lighteye/main/docs/epg/index.json` |

iptv-org's guide coverage is partial by nature. The number above is the **measured** one, with no rounding up. The full list of channels without a guide is in `data/epg-coverage.json`.

### Guide sources

| Source | Kind | OK | Channels requested | Channels with a guide | Programmes | Note |
| --- | --- | --- | --- | --- | --- | --- |
| mi.tv | grabber | yes | 218 | 201 | 10503 | - |
| meuguia.tv | grabber | yes | 36 | 20 | 424 | - |
| meo.pt | grabber | yes | 53 | 51 | 1785 | - |
| nostv.pt | grabber | yes | 40 | 23 | 471 | - |
| gatotv.com | grabber | yes | 135 | 120 | 3912 | - |
| pluto.tv | grabber | yes | 400 | 388 | 12371 | - |
| kanya-us | published | yes | n/a | 353 | 10661 | - |
| kanya-ke | published | yes | n/a | 0 | 0 | - |

## Playlists

| File | Contents | Channels | Entries | Sections |
| --- | --- | --- | --- | --- |
| `playlist.m3u` | Main (all sections, validated) | 7899 | 7899 | 100 |
| `playlist-br.m3u` | Brazil | 305 | 305 | 13 |
| `playlist-pt.m3u` | Portuguese (PT + Portuguese-speaking) | 360 | 360 | 33 |
| `playlist-movies.m3u` | Movies | 503 | 503 | 10 |
| `playlist-series.m3u` | Series (TV shows) | 347 | 347 | 14 |
| `playlist-sports.m3u` | Sports | 343 | 343 | 9 |
| `playlist-international.m3u` | International (everything outside Brazil) | 7594 | 7594 | 87 |
| `playlist-all.m3u` | Everything, including unverified and unavailable | 12826 | 18997 | 101 |

## Known limitations

- Results from 2 observation points (local-br, github-us) are reported separately and **do not add up**: the same stream can be WORKING at one and GEO_BLOCKED at another.
- 3717 channels have never been checked. The per-run cap is `validation.maxChecksPerRun` = 1200; coverage grows each round.
- Measured guide coverage: 967 of 7899 channels in the main playlist (6932 without a guide). Measured, with no rounding up.
- 9302 channels are served over HLS. ffprobe does not open the subtitle variant playlist, so **absence of a subtitle track does not prove absence of subtitles** on those channels.
- No playlist performs automatic failover. Alternative streams are kept in `data/channels.json`, but switching streams is up to the player: the project neither implements nor has tested failover, so it does not claim one exists.
- Nothing here circumvents DRM, authentication, paywalls or geoblocking. `GEO_BLOCKED` is only a diagnostic label, based on HTTP 451 or explicit text in the response.
- 2300 streams have no channel metadata in the source. They stay out of the validated playlists and appear only in `playlist-all.m3u`, because classifying by channel name would be guessing.
