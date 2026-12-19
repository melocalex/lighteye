# Status dashboard

Generated at **2026-12-19T12:06:45.840Z**.

## Discovery

| Metric | Value |
| --- | --- |
| Channels discovered | 12848 |
| Streams discovered (unique URLs) | 19019 |
| Duplicate URLs collapsed | 11543 |
| Channels with no metadata in the source | 2301 |

## Validation

A validation result depends on where the probe runs. The GitHub Actions runner sits in the United States and sees different availability than a machine in Brazil. **Numbers from different observation points do not add up.**

| Status | github-us | local-br |
| --- | --- | --- |
| WORKING | 11098 | 2181 |
| UNSTABLE | 627 | 79 |
| OFFLINE | 3899 | 1002 |
| TIMEOUT | 384 | 196 |
| GEO_BLOCKED | 19 | 0 |
| AUTH_REQUIRED | 39 | 20 |
| UNSUPPORTED | 729 | 140 |
| UNKNOWN | 0 | 0 |

| Observation point | Last run | Checked | Eligible | Fresh (skipped) |
| --- | --- | --- | --- | --- |

## Status per channel

A channel's status is the best among its streams. `UNKNOWN` dominates because each run checks at most `validation.maxChecksPerRun` streams, and a channel with any stream not yet checked counts as unknown, not as unavailable.

| Status | Channels |
| --- | --- |
| WORKING | 8408 |
| UNSTABLE | 388 |
| OFFLINE | 0 |
| TIMEOUT | 243 |
| GEO_BLOCKED | 0 |
| AUTH_REQUIRED | 0 |
| UNSUPPORTED | 0 |
| UNKNOWN | 3749 |

## Published channels

These are the channels that enter the validated playlists: eligible **and** carrying metadata in the source. A stream with no channel metadata is never published, so it is not counted here — there were 976 such streams in this run, and they appear only in `playlist-all.m3u`.

| Metric | Value |
| --- | --- |
| Channels published in the main playlist | 7820 |
| Of those, status WORKING | 7450 |
| Of those, unstable | 370 |
| Brazilian channels | 305 |
| International channels | 7515 |
| With an alternative stream kept | 2302 |
| With guide coverage | 931 |
| With **verified** Portuguese audio | 58 |
| With **verified** subtitles | 1211 |
| With unreliable subtitle detection (HLS) | 7681 |

### By country group

| Group | Published channels |
| --- | --- |
| OTHER | 4300 |
| LATAM | 1342 |
| US | 1266 |
| BR | 305 |
| ES | 237 |
| UK | 179 |
| INT | 152 |
| PT | 39 |

### By category

| Category | Published channels |
| --- | --- |
| Geral | 2828 |
| Notícias | 836 |
| Entretenimento | 717 |
| Cultura | 698 |
| Música | 593 |
| Filmes | 492 |
| Variedades | 376 |
| Esportes | 326 |
| Infantil | 307 |
| Séries | 307 |
| Documentários | 161 |
| Educação | 114 |
| Animação | 65 |

## Programme guide

| Metric | Value |
| --- | --- |
| Channels requested from the guide | 7820 |
| Channels with a guide | 931 |
| Measured coverage | 11.91% |
| Programmes in the guide | 39792 |
| Horizon | 72 h |
| Channels without a guide | 6889 |

### Per-channel slices

A short guide in JSON, one file per channel, for consumers that do not parse XMLTV. Times are **epoch seconds, UTC**. The index publishes the ready-made file name, so a consumer never has to reproduce any `tvg-id` transformation.

| Metric | Value |
| --- | --- |
| Files | 931 |
| Programmes | 29578 |
| Window | 24 h |
| Total size | 6674.1 KB |
| Largest file | 69.2 KB |
| Index | `https://raw.githubusercontent.com/melocalex/lighteye/main/docs/epg/index.json` |

iptv-org's guide coverage is partial by nature. The number above is the **measured** one, with no rounding up. The full list of channels without a guide is in `data/epg-coverage.json`.

### Guide sources

| Source | Kind | OK | Channels requested | Channels with a guide | Programmes | Note |
| --- | --- | --- | --- | --- | --- | --- |
| mi.tv | grabber | yes | 213 | 197 | 9717 | - |
| meuguia.tv | grabber | yes | 37 | 24 | 714 | - |
| meo.pt | grabber | yes | 52 | 50 | 1859 | - |
| nostv.pt | grabber | yes | 39 | 26 | 566 | - |
| gatotv.com | grabber | yes | 124 | 123 | 4639 | - |
| pluto.tv | grabber | yes | 400 | 388 | 12150 | - |
| kanya-us | published | yes | n/a | 331 | 10147 | - |
| kanya-ke | published | yes | n/a | 0 | 0 | - |

## Playlists

| File | Contents | Channels | Entries | Sections |
| --- | --- | --- | --- | --- |
| `playlist.m3u` | Main (all sections, validated) | 7820 | 7820 | 100 |
| `playlist-br.m3u` | Brazil | 305 | 305 | 13 |
| `playlist-pt.m3u` | Portuguese (PT + Portuguese-speaking) | 360 | 360 | 33 |
| `playlist-movies.m3u` | Movies | 494 | 494 | 10 |
| `playlist-series.m3u` | Series (TV shows) | 349 | 349 | 14 |
| `playlist-sports.m3u` | Sports | 328 | 328 | 9 |
| `playlist-international.m3u` | International (everything outside Brazil) | 7515 | 7515 | 87 |
| `playlist-all.m3u` | Everything, including unverified and unavailable | 12788 | 18940 | 101 |

## Known limitations

- Results from 2 observation points (local-br, github-us) are reported separately and **do not add up**: the same stream can be WORKING at one and GEO_BLOCKED at another.
- 3749 channels have never been checked. The per-run cap is `validation.maxChecksPerRun` = 1200; coverage grows each round.
- Measured guide coverage: 931 of 7820 channels in the main playlist (6889 without a guide). Measured, with no rounding up.
- 9221 channels are served over HLS. ffprobe does not open the subtitle variant playlist, so **absence of a subtitle track does not prove absence of subtitles** on those channels.
- No playlist performs automatic failover. Alternative streams are kept in `data/channels.json`, but switching streams is up to the player: the project neither implements nor has tested failover, so it does not claim one exists.
- Nothing here circumvents DRM, authentication, paywalls or geoblocking. `GEO_BLOCKED` is only a diagnostic label, based on HTTP 451 or explicit text in the response.
- 2301 streams have no channel metadata in the source. They stay out of the validated playlists and appear only in `playlist-all.m3u`, because classifying by channel name would be guessing.
