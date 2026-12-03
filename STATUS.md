# Status dashboard

Generated at **2026-12-03T07:12:48.979Z**.

## Discovery

| Metric | Value |
| --- | --- |
| Channels discovered | 12734 |
| Streams discovered (unique URLs) | 18798 |
| Duplicate URLs collapsed | 11435 |
| Channels with no metadata in the source | 2289 |

## Validation

A validation result depends on where the probe runs. The GitHub Actions runner sits in the United States and sees different availability than a machine in Brazil. **Numbers from different observation points do not add up.**

| Status | github-us | local-br |
| --- | --- | --- |
| WORKING | 10968 | 2269 |
| UNSTABLE | 494 | 79 |
| OFFLINE | 3966 | 1036 |
| TIMEOUT | 330 | 195 |
| GEO_BLOCKED | 18 | 0 |
| AUTH_REQUIRED | 33 | 20 |
| UNSUPPORTED | 736 | 140 |
| UNKNOWN | 0 | 0 |

| Observation point | Last run | Checked | Eligible | Fresh (skipped) |
| --- | --- | --- | --- | --- |

## Status per channel

A channel's status is the best among its streams. `UNKNOWN` dominates because each run checks at most `validation.maxChecksPerRun` streams, and a channel with any stream not yet checked counts as unknown, not as unavailable.

| Status | Channels |
| --- | --- |
| WORKING | 8381 |
| UNSTABLE | 302 |
| OFFLINE | 0 |
| TIMEOUT | 218 |
| GEO_BLOCKED | 0 |
| AUTH_REQUIRED | 0 |
| UNSUPPORTED | 0 |
| UNKNOWN | 3762 |

## Published channels

These are the channels that enter the validated playlists: eligible **and** carrying metadata in the source. A stream with no channel metadata is never published, so it is not counted here — there were 957 such streams in this run, and they appear only in `playlist-all.m3u`.

| Metric | Value |
| --- | --- |
| Channels published in the main playlist | 7726 |
| Of those, status WORKING | 7442 |
| Of those, unstable | 284 |
| Brazilian channels | 295 |
| International channels | 7431 |
| With an alternative stream kept | 2368 |
| With guide coverage | 917 |
| With **verified** Portuguese audio | 55 |
| With **verified** subtitles | 1231 |
| With unreliable subtitle detection (HLS) | 7579 |

### By country group

| Group | Published channels |
| --- | --- |
| OTHER | 4333 |
| LATAM | 1304 |
| US | 1258 |
| BR | 295 |
| ES | 209 |
| UK | 157 |
| INT | 130 |
| PT | 40 |

### By category

| Category | Published channels |
| --- | --- |
| Geral | 2820 |
| Notícias | 829 |
| Cultura | 702 |
| Entretenimento | 688 |
| Música | 606 |
| Filmes | 463 |
| Variedades | 381 |
| Infantil | 311 |
| Séries | 296 |
| Esportes | 294 |
| Documentários | 162 |
| Educação | 118 |
| Animação | 56 |

## Programme guide

| Metric | Value |
| --- | --- |
| Channels requested from the guide | 7726 |
| Channels with a guide | 917 |
| Measured coverage | 11.87% |
| Programmes in the guide | 43510 |
| Horizon | 72 h |
| Channels without a guide | 6809 |

### Per-channel slices

A short guide in JSON, one file per channel, for consumers that do not parse XMLTV. Times are **epoch seconds, UTC**. The index publishes the ready-made file name, so a consumer never has to reproduce any `tvg-id` transformation.

| Metric | Value |
| --- | --- |
| Files | 917 |
| Programmes | 29320 |
| Window | 24 h |
| Total size | 6730.1 KB |
| Largest file | 67.3 KB |
| Index | `https://raw.githubusercontent.com/melocalex/lighteye/main/docs/epg/index.json` |

iptv-org's guide coverage is partial by nature. The number above is the **measured** one, with no rounding up. The full list of channels without a guide is in `data/epg-coverage.json`.

### Guide sources

| Source | Kind | OK | Channels requested | Channels with a guide | Programmes | Note |
| --- | --- | --- | --- | --- | --- | --- |
| mi.tv | grabber | yes | 206 | 191 | 11551 | - |
| meuguia.tv | grabber | yes | 33 | 0 | 0 | - |
| meo.pt | grabber | yes | 51 | 51 | 2339 | - |
| nostv.pt | grabber | yes | 38 | 24 | 715 | - |
| gatotv.com | grabber | yes | 122 | 118 | 5160 | - |
| pluto.tv | grabber | yes | 400 | 388 | 12011 | - |
| kanya-us | published | yes | n/a | 328 | 11734 | - |
| kanya-ke | published | yes | n/a | 0 | 0 | - |

## Playlists

| File | Contents | Channels | Entries | Sections |
| --- | --- | --- | --- | --- |
| `playlist.m3u` | Main (all sections, validated) | 7726 | 7726 | 100 |
| `playlist-br.m3u` | Brazil | 295 | 295 | 13 |
| `playlist-pt.m3u` | Portuguese (PT + Portuguese-speaking) | 352 | 352 | 33 |
| `playlist-movies.m3u` | Movies | 465 | 465 | 10 |
| `playlist-series.m3u` | Series (TV shows) | 337 | 337 | 14 |
| `playlist-sports.m3u` | Sports | 296 | 296 | 9 |
| `playlist-international.m3u` | International (everything outside Brazil) | 7431 | 7431 | 87 |
| `playlist-all.m3u` | Everything, including unverified and unavailable | 12663 | 18699 | 101 |

## Known limitations

- Results from 2 observation points (local-br, github-us) are reported separately and **do not add up**: the same stream can be WORKING at one and GEO_BLOCKED at another.
- 3762 channels have never been checked. The per-run cap is `validation.maxChecksPerRun` = 1200; coverage grows each round.
- Measured guide coverage: 917 of 7726 channels in the main playlist (6809 without a guide). Measured, with no rounding up.
- 8979 channels are served over HLS. ffprobe does not open the subtitle variant playlist, so **absence of a subtitle track does not prove absence of subtitles** on those channels.
- No playlist performs automatic failover. Alternative streams are kept in `data/channels.json`, but switching streams is up to the player: the project neither implements nor has tested failover, so it does not claim one exists.
- Nothing here circumvents DRM, authentication, paywalls or geoblocking. `GEO_BLOCKED` is only a diagnostic label, based on HTTP 451 or explicit text in the response.
- 2289 streams have no channel metadata in the source. They stay out of the validated playlists and appear only in `playlist-all.m3u`, because classifying by channel name would be guessing.
