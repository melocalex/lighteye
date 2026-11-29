# Status dashboard

Generated at **2026-11-29T15:40:15.754Z**.

## Discovery

| Metric | Value |
| --- | --- |
| Channels discovered | 12960 |
| Streams discovered (unique URLs) | 19426 |
| Duplicate URLs collapsed | 11589 |
| Channels with no metadata in the source | 2412 |

## Validation

A validation result depends on where the probe runs. The GitHub Actions runner sits in the United States and sees different availability than a machine in Brazil. **Numbers from different observation points do not add up.**

| Status | github-us | local-br |
| --- | --- | --- |
| WORKING | 11052 | 2303 |
| UNSTABLE | 478 | 86 |
| OFFLINE | 4377 | 1130 |
| TIMEOUT | 341 | 202 |
| GEO_BLOCKED | 19 | 0 |
| AUTH_REQUIRED | 32 | 20 |
| UNSUPPORTED | 749 | 140 |
| UNKNOWN | 0 | 0 |

| Observation point | Last run | Checked | Eligible | Fresh (skipped) |
| --- | --- | --- | --- | --- |

## Status per channel

A channel's status is the best among its streams. `UNKNOWN` dominates because each run checks at most `validation.maxChecksPerRun` streams, and a channel with any stream not yet checked counts as unknown, not as unavailable.

| Status | Channels |
| --- | --- |
| WORKING | 8441 |
| UNSTABLE | 289 |
| OFFLINE | 0 |
| TIMEOUT | 220 |
| GEO_BLOCKED | 0 |
| AUTH_REQUIRED | 0 |
| UNSUPPORTED | 0 |
| UNKNOWN | 3939 |

## Published channels

These are the channels that enter the validated playlists: eligible **and** carrying metadata in the source. A stream with no channel metadata is never published, so it is not counted here — there were 988 such streams in this run, and they appear only in `playlist-all.m3u`.

| Metric | Value |
| --- | --- |
| Channels published in the main playlist | 7742 |
| Of those, status WORKING | 7476 |
| Of those, unstable | 266 |
| Brazilian channels | 295 |
| International channels | 7447 |
| With an alternative stream kept | 2394 |
| With guide coverage | 700 |
| With **verified** Portuguese audio | 57 |
| With **verified** subtitles | 1237 |
| With unreliable subtitle detection (HLS) | 7583 |

### By country group

| Group | Published channels |
| --- | --- |
| OTHER | 4356 |
| LATAM | 1295 |
| US | 1257 |
| BR | 295 |
| ES | 213 |
| UK | 156 |
| INT | 129 |
| PT | 41 |

### By category

| Category | Published channels |
| --- | --- |
| Geral | 2810 |
| Notícias | 823 |
| Cultura | 699 |
| Entretenimento | 691 |
| Música | 602 |
| Filmes | 488 |
| Variedades | 382 |
| Infantil | 318 |
| Séries | 299 |
| Esportes | 294 |
| Documentários | 163 |
| Educação | 118 |
| Animação | 55 |

## Programme guide

| Metric | Value |
| --- | --- |
| Channels requested from the guide | 7742 |
| Channels with a guide | 700 |
| Measured coverage | 9.04% |
| Programmes in the guide | 28394 |
| Horizon | 72 h |
| Channels without a guide | 7042 |

### Per-channel slices

A short guide in JSON, one file per channel, for consumers that do not parse XMLTV. Times are **epoch seconds, UTC**. The index publishes the ready-made file name, so a consumer never has to reproduce any `tvg-id` transformation.

| Metric | Value |
| --- | --- |
| Files | 700 |
| Programmes | 22503 |
| Window | 24 h |
| Total size | 5165.3 KB |
| Largest file | 73.1 KB |
| Index | `https://raw.githubusercontent.com/melocalex/lighteye/main/docs/epg/index.json` |

iptv-org's guide coverage is partial by nature. The number above is the **measured** one, with no rounding up. The full list of channels without a guide is in `data/epg-coverage.json`.

### Guide sources

| Source | Kind | OK | Channels requested | Channels with a guide | Programmes | Note |
| --- | --- | --- | --- | --- | --- | --- |
| mi.tv | grabber | yes | 208 | 193 | 9245 | - |
| meuguia.tv | grabber | yes | 33 | 15 | 140 | - |
| meo.pt | grabber | yes | 52 | 52 | 1856 | - |
| nostv.pt | grabber | yes | 37 | 28 | 708 | - |
| gatotv.com | grabber | yes | 125 | 121 | 4416 | - |
| pluto.tv | grabber | yes | 400 | 387 | 12029 | - |
| kanya-us | published | yes | n/a | 0 | 0 | - |
| kanya-ke | published | yes | n/a | 0 | 0 | - |

## Playlists

| File | Contents | Channels | Entries | Sections |
| --- | --- | --- | --- | --- |
| `playlist.m3u` | Main (all sections, validated) | 7742 | 7742 | 100 |
| `playlist-br.m3u` | Brazil | 295 | 295 | 13 |
| `playlist-pt.m3u` | Portuguese (PT + Portuguese-speaking) | 352 | 352 | 33 |
| `playlist-movies.m3u` | Movies | 490 | 490 | 10 |
| `playlist-series.m3u` | Series (TV shows) | 340 | 340 | 14 |
| `playlist-sports.m3u` | Sports | 296 | 296 | 9 |
| `playlist-international.m3u` | International (everything outside Brazil) | 7447 | 7447 | 87 |
| `playlist-all.m3u` | Everything, including unverified and unavailable | 12889 | 19326 | 101 |

## Known limitations

- Results from 2 observation points (local-br, github-us) are reported separately and **do not add up**: the same stream can be WORKING at one and GEO_BLOCKED at another.
- 3939 channels have never been checked. The per-run cap is `validation.maxChecksPerRun` = 1200; coverage grows each round.
- Measured guide coverage: 700 of 7742 channels in the main playlist (7042 without a guide). Measured, with no rounding up.
- 8962 channels are served over HLS. ffprobe does not open the subtitle variant playlist, so **absence of a subtitle track does not prove absence of subtitles** on those channels.
- No playlist performs automatic failover. Alternative streams are kept in `data/channels.json`, but switching streams is up to the player: the project neither implements nor has tested failover, so it does not claim one exists.
- Nothing here circumvents DRM, authentication, paywalls or geoblocking. `GEO_BLOCKED` is only a diagnostic label, based on HTTP 451 or explicit text in the response.
- 2412 streams have no channel metadata in the source. They stay out of the validated playlists and appear only in `playlist-all.m3u`, because classifying by channel name would be guessing.
