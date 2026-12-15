# Status dashboard

Generated at **2026-12-15T01:39:09.623Z**.

## Discovery

| Metric | Value |
| --- | --- |
| Channels discovered | 12838 |
| Streams discovered (unique URLs) | 19067 |
| Duplicate URLs collapsed | 11525 |
| Channels with no metadata in the source | 2310 |

## Validation

A validation result depends on where the probe runs. The GitHub Actions runner sits in the United States and sees different availability than a machine in Brazil. **Numbers from different observation points do not add up.**

| Status | github-us | local-br |
| --- | --- | --- |
| WORKING | 11132 | 2222 |
| UNSTABLE | 573 | 79 |
| OFFLINE | 3940 | 1020 |
| TIMEOUT | 381 | 196 |
| GEO_BLOCKED | 18 | 0 |
| AUTH_REQUIRED | 44 | 20 |
| UNSUPPORTED | 740 | 140 |
| UNKNOWN | 0 | 0 |

| Observation point | Last run | Checked | Eligible | Fresh (skipped) |
| --- | --- | --- | --- | --- |

## Status per channel

A channel's status is the best among its streams. `UNKNOWN` dominates because each run checks at most `validation.maxChecksPerRun` streams, and a channel with any stream not yet checked counts as unknown, not as unavailable.

| Status | Channels |
| --- | --- |
| WORKING | 8420 |
| UNSTABLE | 356 |
| OFFLINE | 0 |
| TIMEOUT | 246 |
| GEO_BLOCKED | 0 |
| AUTH_REQUIRED | 0 |
| UNSUPPORTED | 0 |
| UNKNOWN | 3752 |

## Published channels

These are the channels that enter the validated playlists: eligible **and** carrying metadata in the source. A stream with no channel metadata is never published, so it is not counted here — there were 975 such streams in this run, and they appear only in `playlist-all.m3u`.

| Metric | Value |
| --- | --- |
| Channels published in the main playlist | 7801 |
| Of those, status WORKING | 7463 |
| Of those, unstable | 338 |
| Brazilian channels | 316 |
| International channels | 7485 |
| With an alternative stream kept | 2320 |
| With guide coverage | 935 |
| With **verified** Portuguese audio | 80 |
| With **verified** subtitles | 1204 |
| With unreliable subtitle detection (HLS) | 7661 |

### By country group

| Group | Published channels |
| --- | --- |
| OTHER | 4275 |
| LATAM | 1346 |
| US | 1276 |
| BR | 316 |
| ES | 232 |
| UK | 165 |
| INT | 154 |
| PT | 37 |

### By category

| Category | Published channels |
| --- | --- |
| Geral | 2833 |
| Notícias | 842 |
| Entretenimento | 705 |
| Cultura | 702 |
| Música | 608 |
| Filmes | 473 |
| Variedades | 381 |
| Esportes | 308 |
| Séries | 306 |
| Infantil | 303 |
| Documentários | 160 |
| Educação | 115 |
| Animação | 65 |

## Programme guide

| Metric | Value |
| --- | --- |
| Channels requested from the guide | 7801 |
| Channels with a guide | 935 |
| Measured coverage | 11.99% |
| Programmes in the guide | 41037 |
| Horizon | 72 h |
| Channels without a guide | 6866 |

### Per-channel slices

A short guide in JSON, one file per channel, for consumers that do not parse XMLTV. Times are **epoch seconds, UTC**. The index publishes the ready-made file name, so a consumer never has to reproduce any `tvg-id` transformation.

| Metric | Value |
| --- | --- |
| Files | 935 |
| Programmes | 28247 |
| Window | 24 h |
| Total size | 6421.2 KB |
| Largest file | 63.1 KB |
| Index | `https://raw.githubusercontent.com/melocalex/lighteye/main/docs/epg/index.json` |

iptv-org's guide coverage is partial by nature. The number above is the **measured** one, with no rounding up. The full list of channels without a guide is in `data/epg-coverage.json`.

### Guide sources

| Source | Kind | OK | Channels requested | Channels with a guide | Programmes | Note |
| --- | --- | --- | --- | --- | --- | --- |
| mi.tv | grabber | yes | 218 | 203 | 12634 | - |
| meuguia.tv | grabber | yes | 45 | 41 | 952 | - |
| meo.pt | grabber | yes | 51 | 51 | 2663 | - |
| nostv.pt | grabber | yes | 40 | 26 | 687 | - |
| gatotv.com | grabber | yes | 120 | 119 | 5348 | - |
| pluto.tv | grabber | yes | 400 | 388 | 12408 | - |
| kanya-us | published | yes | n/a | 321 | 6345 | - |
| kanya-ke | published | yes | n/a | 0 | 0 | - |

## Playlists

| File | Contents | Channels | Entries | Sections |
| --- | --- | --- | --- | --- |
| `playlist.m3u` | Main (all sections, validated) | 7801 | 7801 | 100 |
| `playlist-br.m3u` | Brazil | 316 | 316 | 13 |
| `playlist-pt.m3u` | Portuguese (PT + Portuguese-speaking) | 372 | 372 | 35 |
| `playlist-movies.m3u` | Movies | 475 | 475 | 10 |
| `playlist-series.m3u` | Series (TV shows) | 349 | 349 | 15 |
| `playlist-sports.m3u` | Sports | 310 | 310 | 9 |
| `playlist-international.m3u` | International (everything outside Brazil) | 7485 | 7485 | 87 |
| `playlist-all.m3u` | Everything, including unverified and unavailable | 12774 | 18983 | 101 |

## Known limitations

- Results from 2 observation points (local-br, github-us) are reported separately and **do not add up**: the same stream can be WORKING at one and GEO_BLOCKED at another.
- 3752 channels have never been checked. The per-run cap is `validation.maxChecksPerRun` = 1200; coverage grows each round.
- Measured guide coverage: 935 of 7801 channels in the main playlist (6866 without a guide). Measured, with no rounding up.
- 9090 channels are served over HLS. ffprobe does not open the subtitle variant playlist, so **absence of a subtitle track does not prove absence of subtitles** on those channels.
- No playlist performs automatic failover. Alternative streams are kept in `data/channels.json`, but switching streams is up to the player: the project neither implements nor has tested failover, so it does not claim one exists.
- Nothing here circumvents DRM, authentication, paywalls or geoblocking. `GEO_BLOCKED` is only a diagnostic label, based on HTTP 451 or explicit text in the response.
- 2310 streams have no channel metadata in the source. They stay out of the validated playlists and appear only in `playlist-all.m3u`, because classifying by channel name would be guessing.
