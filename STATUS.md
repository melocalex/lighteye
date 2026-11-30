# Status dashboard

Generated at **2026-11-30T19:13:30.032Z**.

## Discovery

| Metric | Value |
| --- | --- |
| Channels discovered | 12978 |
| Streams discovered (unique URLs) | 19451 |
| Duplicate URLs collapsed | 11607 |
| Channels with no metadata in the source | 2416 |

## Validation

A validation result depends on where the probe runs. The GitHub Actions runner sits in the United States and sees different availability than a machine in Brazil. **Numbers from different observation points do not add up.**

| Status | github-us | local-br |
| --- | --- | --- |
| WORKING | 11037 | 2302 |
| UNSTABLE | 482 | 86 |
| OFFLINE | 4410 | 1130 |
| TIMEOUT | 346 | 202 |
| GEO_BLOCKED | 19 | 0 |
| AUTH_REQUIRED | 33 | 20 |
| UNSUPPORTED | 746 | 140 |
| UNKNOWN | 0 | 0 |

| Observation point | Last run | Checked | Eligible | Fresh (skipped) |
| --- | --- | --- | --- | --- |

## Status per channel

A channel's status is the best among its streams. `UNKNOWN` dominates because each run checks at most `validation.maxChecksPerRun` streams, and a channel with any stream not yet checked counts as unknown, not as unavailable.

| Status | Channels |
| --- | --- |
| WORKING | 8440 |
| UNSTABLE | 290 |
| OFFLINE | 0 |
| TIMEOUT | 222 |
| GEO_BLOCKED | 0 |
| AUTH_REQUIRED | 0 |
| UNSUPPORTED | 0 |
| UNKNOWN | 3955 |

## Published channels

These are the channels that enter the validated playlists: eligible **and** carrying metadata in the source. A stream with no channel metadata is never published, so it is not counted here — there were 989 such streams in this run, and they appear only in `playlist-all.m3u`.

| Metric | Value |
| --- | --- |
| Channels published in the main playlist | 7741 |
| Of those, status WORKING | 7474 |
| Of those, unstable | 267 |
| Brazilian channels | 295 |
| International channels | 7446 |
| With an alternative stream kept | 2393 |
| With guide coverage | 917 |
| With **verified** Portuguese audio | 56 |
| With **verified** subtitles | 1235 |
| With unreliable subtitle detection (HLS) | 7583 |

### By country group

| Group | Published channels |
| --- | --- |
| OTHER | 4358 |
| LATAM | 1293 |
| US | 1254 |
| BR | 295 |
| ES | 213 |
| UK | 156 |
| INT | 131 |
| PT | 41 |

### By category

| Category | Published channels |
| --- | --- |
| Geral | 2809 |
| Notícias | 825 |
| Cultura | 700 |
| Entretenimento | 692 |
| Música | 602 |
| Filmes | 486 |
| Variedades | 381 |
| Infantil | 316 |
| Séries | 299 |
| Esportes | 295 |
| Documentários | 163 |
| Educação | 118 |
| Animação | 55 |

## Programme guide

| Metric | Value |
| --- | --- |
| Channels requested from the guide | 7741 |
| Channels with a guide | 917 |
| Measured coverage | 11.85% |
| Programmes in the guide | 35026 |
| Horizon | 72 h |
| Channels without a guide | 6824 |

### Per-channel slices

A short guide in JSON, one file per channel, for consumers that do not parse XMLTV. Times are **epoch seconds, UTC**. The index publishes the ready-made file name, so a consumer never has to reproduce any `tvg-id` transformation.

| Metric | Value |
| --- | --- |
| Files | 917 |
| Programmes | 29262 |
| Window | 24 h |
| Total size | 6680.8 KB |
| Largest file | 57.7 KB |
| Index | `https://raw.githubusercontent.com/melocalex/lighteye/main/docs/epg/index.json` |

iptv-org's guide coverage is partial by nature. The number above is the **measured** one, with no rounding up. The full list of channels without a guide is in `data/epg-coverage.json`.

### Guide sources

| Source | Kind | OK | Channels requested | Channels with a guide | Programmes | Note |
| --- | --- | --- | --- | --- | --- | --- |
| mi.tv | grabber | yes | 206 | 191 | 8490 | - |
| meuguia.tv | grabber | yes | 33 | 28 | 54 | - |
| meo.pt | grabber | yes | 51 | 51 | 1647 | - |
| nostv.pt | grabber | yes | 37 | 25 | 546 | - |
| gatotv.com | grabber | yes | 124 | 119 | 3687 | - |
| pluto.tv | grabber | yes | 400 | 387 | 12352 | - |
| kanya-us | published | yes | n/a | 328 | 8250 | - |
| kanya-ke | published | yes | n/a | 0 | 0 | - |

## Playlists

| File | Contents | Channels | Entries | Sections |
| --- | --- | --- | --- | --- |
| `playlist.m3u` | Main (all sections, validated) | 7741 | 7741 | 100 |
| `playlist-br.m3u` | Brazil | 295 | 295 | 13 |
| `playlist-pt.m3u` | Portuguese (PT + Portuguese-speaking) | 352 | 352 | 33 |
| `playlist-movies.m3u` | Movies | 488 | 488 | 10 |
| `playlist-series.m3u` | Series (TV shows) | 341 | 341 | 14 |
| `playlist-sports.m3u` | Sports | 297 | 297 | 9 |
| `playlist-international.m3u` | International (everything outside Brazil) | 7446 | 7446 | 87 |
| `playlist-all.m3u` | Everything, including unverified and unavailable | 12907 | 19351 | 101 |

## Known limitations

- Results from 2 observation points (local-br, github-us) are reported separately and **do not add up**: the same stream can be WORKING at one and GEO_BLOCKED at another.
- 3955 channels have never been checked. The per-run cap is `validation.maxChecksPerRun` = 1200; coverage grows each round.
- Measured guide coverage: 917 of 7741 channels in the main playlist (6824 without a guide). Measured, with no rounding up.
- 8981 channels are served over HLS. ffprobe does not open the subtitle variant playlist, so **absence of a subtitle track does not prove absence of subtitles** on those channels.
- No playlist performs automatic failover. Alternative streams are kept in `data/channels.json`, but switching streams is up to the player: the project neither implements nor has tested failover, so it does not claim one exists.
- Nothing here circumvents DRM, authentication, paywalls or geoblocking. `GEO_BLOCKED` is only a diagnostic label, based on HTTP 451 or explicit text in the response.
- 2416 streams have no channel metadata in the source. They stay out of the validated playlists and appear only in `playlist-all.m3u`, because classifying by channel name would be guessing.
