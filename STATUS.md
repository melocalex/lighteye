# Status dashboard

Generated at **2026-12-29T15:07:50.557Z**.

## Discovery

| Metric | Value |
| --- | --- |
| Channels discovered | 12439 |
| Streams discovered (unique URLs) | 18260 |
| Duplicate URLs collapsed | 11128 |
| Channels with no metadata in the source | 2278 |

## Validation

A validation result depends on where the probe runs. The GitHub Actions runner sits in the United States and sees different availability than a machine in Brazil. **Numbers from different observation points do not add up.**

| Status | github-us | local-br |
| --- | --- | --- |
| WORKING | 10592 | 2150 |
| UNSTABLE | 745 | 79 |
| OFFLINE | 3547 | 921 |
| TIMEOUT | 394 | 192 |
| GEO_BLOCKED | 19 | 0 |
| AUTH_REQUIRED | 37 | 20 |
| UNSUPPORTED | 732 | 133 |
| UNKNOWN | 0 | 0 |

| Observation point | Last run | Checked | Eligible | Fresh (skipped) |
| --- | --- | --- | --- | --- |

## Status per channel

A channel's status is the best among its streams. `UNKNOWN` dominates because each run checks at most `validation.maxChecksPerRun` streams, and a channel with any stream not yet checked counts as unknown, not as unavailable.

| Status | Channels |
| --- | --- |
| WORKING | 8103 |
| UNSTABLE | 452 |
| OFFLINE | 0 |
| TIMEOUT | 229 |
| GEO_BLOCKED | 0 |
| AUTH_REQUIRED | 0 |
| UNSUPPORTED | 0 |
| UNKNOWN | 3597 |

## Published channels

These are the channels that enter the validated playlists: eligible **and** carrying metadata in the source. A stream with no channel metadata is never published, so it is not counted here — there were 974 such streams in this run, and they appear only in `playlist-all.m3u`.

| Metric | Value |
| --- | --- |
| Channels published in the main playlist | 7581 |
| Of those, status WORKING | 7147 |
| Of those, unstable | 434 |
| Brazilian channels | 286 |
| International channels | 7295 |
| With an alternative stream kept | 2214 |
| With guide coverage | 924 |
| With **verified** Portuguese audio | 46 |
| With **verified** subtitles | 1200 |
| With unreliable subtitle detection (HLS) | 7458 |

### By country group

| Group | Published channels |
| --- | --- |
| OTHER | 4090 |
| LATAM | 1324 |
| US | 1251 |
| BR | 286 |
| ES | 234 |
| UK | 191 |
| INT | 167 |
| PT | 38 |

### By category

| Category | Published channels |
| --- | --- |
| Geral | 2759 |
| Notícias | 811 |
| Cultura | 708 |
| Entretenimento | 704 |
| Música | 582 |
| Filmes | 463 |
| Variedades | 367 |
| Infantil | 297 |
| Séries | 295 |
| Esportes | 265 |
| Documentários | 154 |
| Educação | 115 |
| Animação | 61 |

## Programme guide

| Metric | Value |
| --- | --- |
| Channels requested from the guide | 7581 |
| Channels with a guide | 924 |
| Measured coverage | 12.19% |
| Programmes in the guide | 38997 |
| Horizon | 72 h |
| Channels without a guide | 6657 |

### Per-channel slices

A short guide in JSON, one file per channel, for consumers that do not parse XMLTV. Times are **epoch seconds, UTC**. The index publishes the ready-made file name, so a consumer never has to reproduce any `tvg-id` transformation.

| Metric | Value |
| --- | --- |
| Files | 924 |
| Programmes | 29815 |
| Window | 24 h |
| Total size | 6824.4 KB |
| Largest file | 87.6 KB |
| Index | `https://raw.githubusercontent.com/melocalex/lighteye/main/docs/epg/index.json` |

iptv-org's guide coverage is partial by nature. The number above is the **measured** one, with no rounding up. The full list of channels without a guide is in `data/epg-coverage.json`.

### Guide sources

| Source | Kind | OK | Channels requested | Channels with a guide | Programmes | Note |
| --- | --- | --- | --- | --- | --- | --- |
| mi.tv | grabber | yes | 213 | 197 | 9811 | - |
| meuguia.tv | grabber | yes | 30 | 19 | 313 | - |
| meo.pt | grabber | yes | 49 | 47 | 1602 | - |
| nostv.pt | grabber | yes | 34 | 22 | 410 | - |
| gatotv.com | grabber | yes | 134 | 130 | 4748 | - |
| pluto.tv | grabber | yes | 400 | 388 | 12692 | - |
| kanya-us | published | yes | n/a | 330 | 9421 | - |
| kanya-ke | published | yes | n/a | 0 | 0 | - |

## Playlists

| File | Contents | Channels | Entries | Sections |
| --- | --- | --- | --- | --- |
| `playlist.m3u` | Main (all sections, validated) | 7581 | 7581 | 100 |
| `playlist-br.m3u` | Brazil | 286 | 286 | 13 |
| `playlist-pt.m3u` | Portuguese (PT + Portuguese-speaking) | 338 | 338 | 30 |
| `playlist-movies.m3u` | Movies | 465 | 465 | 10 |
| `playlist-series.m3u` | Series (TV shows) | 333 | 333 | 15 |
| `playlist-sports.m3u` | Sports | 268 | 268 | 9 |
| `playlist-international.m3u` | International (everything outside Brazil) | 7295 | 7295 | 87 |
| `playlist-all.m3u` | Everything, including unverified and unavailable | 12381 | 18187 | 100 |

## Known limitations

- Results from 2 observation points (local-br, github-us) are reported separately and **do not add up**: the same stream can be WORKING at one and GEO_BLOCKED at another.
- 3597 channels have never been checked. The per-run cap is `validation.maxChecksPerRun` = 1200; coverage grows each round.
- Measured guide coverage: 924 of 7581 channels in the main playlist (6657 without a guide). Measured, with no rounding up.
- 9011 channels are served over HLS. ffprobe does not open the subtitle variant playlist, so **absence of a subtitle track does not prove absence of subtitles** on those channels.
- No playlist performs automatic failover. Alternative streams are kept in `data/channels.json`, but switching streams is up to the player: the project neither implements nor has tested failover, so it does not claim one exists.
- Nothing here circumvents DRM, authentication, paywalls or geoblocking. `GEO_BLOCKED` is only a diagnostic label, based on HTTP 451 or explicit text in the response.
- 2278 streams have no channel metadata in the source. They stay out of the validated playlists and appear only in `playlist-all.m3u`, because classifying by channel name would be guessing.
