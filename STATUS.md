# Status dashboard

Generated at **2026-12-09T20:53:58.175Z**.

## Discovery

| Metric | Value |
| --- | --- |
| Channels discovered | 12762 |
| Streams discovered (unique URLs) | 19045 |
| Duplicate URLs collapsed | 11465 |
| Channels with no metadata in the source | 2289 |

## Validation

A validation result depends on where the probe runs. The GitHub Actions runner sits in the United States and sees different availability than a machine in Brazil. **Numbers from different observation points do not add up.**

| Status | github-us | local-br |
| --- | --- | --- |
| WORKING | 11192 | 2237 |
| UNSTABLE | 561 | 79 |
| OFFLINE | 3887 | 1026 |
| TIMEOUT | 366 | 196 |
| GEO_BLOCKED | 18 | 0 |
| AUTH_REQUIRED | 45 | 20 |
| UNSUPPORTED | 741 | 140 |
| UNKNOWN | 0 | 0 |

| Observation point | Last run | Checked | Eligible | Fresh (skipped) |
| --- | --- | --- | --- | --- |

## Status per channel

A channel's status is the best among its streams. `UNKNOWN` dominates because each run checks at most `validation.maxChecksPerRun` streams, and a channel with any stream not yet checked counts as unknown, not as unavailable.

| Status | Channels |
| --- | --- |
| WORKING | 8417 |
| UNSTABLE | 321 |
| OFFLINE | 0 |
| TIMEOUT | 233 |
| GEO_BLOCKED | 0 |
| AUTH_REQUIRED | 0 |
| UNSUPPORTED | 0 |
| UNKNOWN | 3729 |

## Published channels

These are the channels that enter the validated playlists: eligible **and** carrying metadata in the source. A stream with no channel metadata is never published, so it is not counted here — there were 956 such streams in this run, and they appear only in `playlist-all.m3u`.

| Metric | Value |
| --- | --- |
| Channels published in the main playlist | 7782 |
| Of those, status WORKING | 7479 |
| Of those, unstable | 303 |
| Brazilian channels | 299 |
| International channels | 7483 |
| With an alternative stream kept | 2375 |
| With guide coverage | 922 |
| With **verified** Portuguese audio | 59 |
| With **verified** subtitles | 1215 |
| With unreliable subtitle detection (HLS) | 7637 |

### By country group

| Group | Published channels |
| --- | --- |
| OTHER | 4308 |
| LATAM | 1329 |
| US | 1269 |
| BR | 299 |
| ES | 224 |
| UK | 158 |
| INT | 156 |
| PT | 39 |

### By category

| Category | Published channels |
| --- | --- |
| Geral | 2843 |
| Notícias | 837 |
| Entretenimento | 704 |
| Cultura | 702 |
| Música | 604 |
| Filmes | 468 |
| Variedades | 381 |
| Infantil | 306 |
| Séries | 301 |
| Esportes | 296 |
| Documentários | 160 |
| Educação | 117 |
| Animação | 63 |

## Programme guide

| Metric | Value |
| --- | --- |
| Channels requested from the guide | 7782 |
| Channels with a guide | 922 |
| Measured coverage | 11.85% |
| Programmes in the guide | 33735 |
| Horizon | 72 h |
| Channels without a guide | 6860 |

### Per-channel slices

A short guide in JSON, one file per channel, for consumers that do not parse XMLTV. Times are **epoch seconds, UTC**. The index publishes the ready-made file name, so a consumer never has to reproduce any `tvg-id` transformation.

| Metric | Value |
| --- | --- |
| Files | 922 |
| Programmes | 29085 |
| Window | 24 h |
| Total size | 6704.5 KB |
| Largest file | 90.6 KB |
| Index | `https://raw.githubusercontent.com/melocalex/lighteye/main/docs/epg/index.json` |

iptv-org's guide coverage is partial by nature. The number above is the **measured** one, with no rounding up. The full list of channels without a guide is in `data/epg-coverage.json`.

### Guide sources

| Source | Kind | OK | Channels requested | Channels with a guide | Programmes | Note |
| --- | --- | --- | --- | --- | --- | --- |
| mi.tv | grabber | yes | 212 | 197 | 8710 | - |
| meuguia.tv | grabber | yes | 33 | 19 | 350 | - |
| meo.pt | grabber | yes | 50 | 50 | 1535 | - |
| nostv.pt | grabber | yes | 36 | 20 | 287 | - |
| gatotv.com | grabber | yes | 123 | 102 | 2813 | - |
| pluto.tv | grabber | yes | 400 | 388 | 12299 | - |
| kanya-us | published | yes | n/a | 328 | 7741 | - |
| kanya-ke | published | yes | n/a | 0 | 0 | - |

## Playlists

| File | Contents | Channels | Entries | Sections |
| --- | --- | --- | --- | --- |
| `playlist.m3u` | Main (all sections, validated) | 7782 | 7782 | 100 |
| `playlist-br.m3u` | Brazil | 299 | 299 | 13 |
| `playlist-pt.m3u` | Portuguese (PT + Portuguese-speaking) | 355 | 355 | 33 |
| `playlist-movies.m3u` | Movies | 470 | 470 | 10 |
| `playlist-series.m3u` | Series (TV shows) | 342 | 342 | 14 |
| `playlist-sports.m3u` | Sports | 298 | 298 | 9 |
| `playlist-international.m3u` | International (everything outside Brazil) | 7483 | 7483 | 87 |
| `playlist-all.m3u` | Everything, including unverified and unavailable | 12700 | 18964 | 101 |

## Known limitations

- Results from 2 observation points (local-br, github-us) are reported separately and **do not add up**: the same stream can be WORKING at one and GEO_BLOCKED at another.
- 3729 channels have never been checked. The per-run cap is `validation.maxChecksPerRun` = 1200; coverage grows each round.
- Measured guide coverage: 922 of 7782 channels in the main playlist (6860 without a guide). Measured, with no rounding up.
- 8987 channels are served over HLS. ffprobe does not open the subtitle variant playlist, so **absence of a subtitle track does not prove absence of subtitles** on those channels.
- No playlist performs automatic failover. Alternative streams are kept in `data/channels.json`, but switching streams is up to the player: the project neither implements nor has tested failover, so it does not claim one exists.
- Nothing here circumvents DRM, authentication, paywalls or geoblocking. `GEO_BLOCKED` is only a diagnostic label, based on HTTP 451 or explicit text in the response.
- 2289 streams have no channel metadata in the source. They stay out of the validated playlists and appear only in `playlist-all.m3u`, because classifying by channel name would be guessing.
