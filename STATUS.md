# Status dashboard

Generated at **2026-12-04T14:57:13.442Z**.

## Discovery

| Metric | Value |
| --- | --- |
| Channels discovered | 12761 |
| Streams discovered (unique URLs) | 19110 |
| Duplicate URLs collapsed | 11466 |
| Channels with no metadata in the source | 2293 |

## Validation

A validation result depends on where the probe runs. The GitHub Actions runner sits in the United States and sees different availability than a machine in Brazil. **Numbers from different observation points do not add up.**

| Status | github-us | local-br |
| --- | --- | --- |
| WORKING | 11256 | 2269 |
| UNSTABLE | 490 | 79 |
| OFFLINE | 3979 | 1036 |
| TIMEOUT | 330 | 195 |
| GEO_BLOCKED | 18 | 0 |
| AUTH_REQUIRED | 34 | 20 |
| UNSUPPORTED | 747 | 140 |
| UNKNOWN | 0 | 0 |

| Observation point | Last run | Checked | Eligible | Fresh (skipped) |
| --- | --- | --- | --- | --- |

## Status per channel

A channel's status is the best among its streams. `UNKNOWN` dominates because each run checks at most `validation.maxChecksPerRun` streams, and a channel with any stream not yet checked counts as unknown, not as unavailable.

| Status | Channels |
| --- | --- |
| WORKING | 8398 |
| UNSTABLE | 298 |
| OFFLINE | 0 |
| TIMEOUT | 218 |
| GEO_BLOCKED | 0 |
| AUTH_REQUIRED | 0 |
| UNSUPPORTED | 0 |
| UNKNOWN | 3776 |

## Published channels

These are the channels that enter the validated playlists: eligible **and** carrying metadata in the source. A stream with no channel metadata is never published, so it is not counted here — there were 958 such streams in this run, and they appear only in `playlist-all.m3u`.

| Metric | Value |
| --- | --- |
| Channels published in the main playlist | 7738 |
| Of those, status WORKING | 7459 |
| Of those, unstable | 279 |
| Brazilian channels | 294 |
| International channels | 7444 |
| With an alternative stream kept | 2395 |
| With guide coverage | 920 |
| With **verified** Portuguese audio | 57 |
| With **verified** subtitles | 1229 |
| With unreliable subtitle detection (HLS) | 7592 |

### By country group

| Group | Published channels |
| --- | --- |
| OTHER | 4340 |
| LATAM | 1308 |
| US | 1259 |
| BR | 294 |
| ES | 210 |
| UK | 157 |
| INT | 130 |
| PT | 40 |

### By category

| Category | Published channels |
| --- | --- |
| Geral | 2830 |
| Notícias | 830 |
| Cultura | 702 |
| Entretenimento | 688 |
| Música | 606 |
| Filmes | 463 |
| Variedades | 382 |
| Infantil | 308 |
| Séries | 298 |
| Esportes | 295 |
| Documentários | 162 |
| Educação | 118 |
| Animação | 56 |

## Programme guide

| Metric | Value |
| --- | --- |
| Channels requested from the guide | 7738 |
| Channels with a guide | 920 |
| Measured coverage | 11.89% |
| Programmes in the guide | 37378 |
| Horizon | 72 h |
| Channels without a guide | 6818 |

### Per-channel slices

A short guide in JSON, one file per channel, for consumers that do not parse XMLTV. Times are **epoch seconds, UTC**. The index publishes the ready-made file name, so a consumer never has to reproduce any `tvg-id` transformation.

| Metric | Value |
| --- | --- |
| Files | 920 |
| Programmes | 29227 |
| Window | 24 h |
| Total size | 6644.4 KB |
| Largest file | 72.5 KB |
| Index | `https://raw.githubusercontent.com/melocalex/lighteye/main/docs/epg/index.json` |

iptv-org's guide coverage is partial by nature. The number above is the **measured** one, with no rounding up. The full list of channels without a guide is in `data/epg-coverage.json`.

### Guide sources

| Source | Kind | OK | Channels requested | Channels with a guide | Programmes | Note |
| --- | --- | --- | --- | --- | --- | --- |
| mi.tv | grabber | yes | 207 | 192 | 9282 | - |
| meuguia.tv | grabber | yes | 33 | 0 | 0 | - |
| meo.pt | grabber | yes | 50 | 50 | 1912 | - |
| nostv.pt | grabber | yes | 37 | 27 | 668 | - |
| gatotv.com | grabber | yes | 121 | 119 | 4253 | - |
| pluto.tv | grabber | yes | 400 | 388 | 11925 | - |
| kanya-us | published | yes | n/a | 328 | 9338 | - |
| kanya-ke | published | yes | n/a | 0 | 0 | - |

## Playlists

| File | Contents | Channels | Entries | Sections |
| --- | --- | --- | --- | --- |
| `playlist.m3u` | Main (all sections, validated) | 7738 | 7738 | 100 |
| `playlist-br.m3u` | Brazil | 294 | 294 | 13 |
| `playlist-pt.m3u` | Portuguese (PT + Portuguese-speaking) | 351 | 351 | 33 |
| `playlist-movies.m3u` | Movies | 465 | 465 | 10 |
| `playlist-series.m3u` | Series (TV shows) | 339 | 339 | 14 |
| `playlist-sports.m3u` | Sports | 297 | 297 | 9 |
| `playlist-international.m3u` | International (everything outside Brazil) | 7444 | 7444 | 87 |
| `playlist-all.m3u` | Everything, including unverified and unavailable | 12690 | 19011 | 101 |

## Known limitations

- Results from 2 observation points (local-br, github-us) are reported separately and **do not add up**: the same stream can be WORKING at one and GEO_BLOCKED at another.
- 3776 channels have never been checked. The per-run cap is `validation.maxChecksPerRun` = 1200; coverage grows each round.
- Measured guide coverage: 920 of 7738 channels in the main playlist (6818 without a guide). Measured, with no rounding up.
- 9009 channels are served over HLS. ffprobe does not open the subtitle variant playlist, so **absence of a subtitle track does not prove absence of subtitles** on those channels.
- No playlist performs automatic failover. Alternative streams are kept in `data/channels.json`, but switching streams is up to the player: the project neither implements nor has tested failover, so it does not claim one exists.
- Nothing here circumvents DRM, authentication, paywalls or geoblocking. `GEO_BLOCKED` is only a diagnostic label, based on HTTP 451 or explicit text in the response.
- 2293 streams have no channel metadata in the source. They stay out of the validated playlists and appear only in `playlist-all.m3u`, because classifying by channel name would be guessing.
