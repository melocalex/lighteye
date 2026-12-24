# Status dashboard

Generated at **2026-12-24T13:54:38.140Z**.

## Discovery

| Metric | Value |
| --- | --- |
| Channels discovered | 12758 |
| Streams discovered (unique URLs) | 18730 |
| Duplicate URLs collapsed | 11451 |
| Channels with no metadata in the source | 2282 |

## Validation

A validation result depends on where the probe runs. The GitHub Actions runner sits in the United States and sees different availability than a machine in Brazil. **Numbers from different observation points do not add up.**

| Status | github-us | local-br |
| --- | --- | --- |
| WORKING | 11039 | 2170 |
| UNSTABLE | 684 | 79 |
| OFFLINE | 3625 | 963 |
| TIMEOUT | 389 | 196 |
| GEO_BLOCKED | 19 | 0 |
| AUTH_REQUIRED | 35 | 20 |
| UNSUPPORTED | 737 | 138 |
| UNKNOWN | 0 | 0 |

| Observation point | Last run | Checked | Eligible | Fresh (skipped) |
| --- | --- | --- | --- | --- |

## Status per channel

A channel's status is the best among its streams. `UNKNOWN` dominates because each run checks at most `validation.maxChecksPerRun` streams, and a channel with any stream not yet checked counts as unknown, not as unavailable.

| Status | Channels |
| --- | --- |
| WORKING | 8424 |
| UNSTABLE | 427 |
| OFFLINE | 0 |
| TIMEOUT | 236 |
| GEO_BLOCKED | 0 |
| AUTH_REQUIRED | 0 |
| UNSUPPORTED | 0 |
| UNKNOWN | 3611 |

## Published channels

These are the channels that enter the validated playlists: eligible **and** carrying metadata in the source. A stream with no channel metadata is never published, so it is not counted here — there were 978 such streams in this run, and they appear only in `playlist-all.m3u`.

| Metric | Value |
| --- | --- |
| Channels published in the main playlist | 7873 |
| Of those, status WORKING | 7464 |
| Of those, unstable | 409 |
| Brazilian channels | 297 |
| International channels | 7576 |
| With an alternative stream kept | 2281 |
| With guide coverage | 966 |
| With **verified** Portuguese audio | 48 |
| With **verified** subtitles | 1202 |
| With unreliable subtitle detection (HLS) | 7745 |

### By country group

| Group | Published channels |
| --- | --- |
| OTHER | 4322 |
| LATAM | 1336 |
| US | 1293 |
| BR | 297 |
| ES | 255 |
| UK | 177 |
| INT | 154 |
| PT | 39 |

### By category

| Category | Published channels |
| --- | --- |
| Geral | 2825 |
| Notícias | 835 |
| Entretenimento | 728 |
| Cultura | 704 |
| Música | 585 |
| Filmes | 500 |
| Variedades | 378 |
| Esportes | 345 |
| Infantil | 323 |
| Séries | 306 |
| Documentários | 165 |
| Educação | 115 |
| Animação | 64 |

## Programme guide

| Metric | Value |
| --- | --- |
| Channels requested from the guide | 7873 |
| Channels with a guide | 966 |
| Measured coverage | 12.27% |
| Programmes in the guide | 40150 |
| Horizon | 72 h |
| Channels without a guide | 6907 |

### Per-channel slices

A short guide in JSON, one file per channel, for consumers that do not parse XMLTV. Times are **epoch seconds, UTC**. The index publishes the ready-made file name, so a consumer never has to reproduce any `tvg-id` transformation.

| Metric | Value |
| --- | --- |
| Files | 966 |
| Programmes | 30480 |
| Window | 24 h |
| Total size | 6934.9 KB |
| Largest file | 73.3 KB |
| Index | `https://raw.githubusercontent.com/melocalex/lighteye/main/docs/epg/index.json` |

iptv-org's guide coverage is partial by nature. The number above is the **measured** one, with no rounding up. The full list of channels without a guide is in `data/epg-coverage.json`.

### Guide sources

| Source | Kind | OK | Channels requested | Channels with a guide | Programmes | Note |
| --- | --- | --- | --- | --- | --- | --- |
| mi.tv | grabber | yes | 217 | 200 | 10030 | - |
| meuguia.tv | grabber | yes | 32 | 16 | 160 | - |
| meo.pt | grabber | yes | 52 | 50 | 1717 | - |
| nostv.pt | grabber | yes | 39 | 24 | 472 | - |
| gatotv.com | grabber | yes | 144 | 140 | 5117 | - |
| pluto.tv | grabber | yes | 400 | 387 | 12379 | - |
| kanya-us | published | yes | n/a | 353 | 10275 | - |
| kanya-ke | published | yes | n/a | 0 | 0 | - |

## Playlists

| File | Contents | Channels | Entries | Sections |
| --- | --- | --- | --- | --- |
| `playlist.m3u` | Main (all sections, validated) | 7873 | 7873 | 100 |
| `playlist-br.m3u` | Brazil | 297 | 297 | 13 |
| `playlist-pt.m3u` | Portuguese (PT + Portuguese-speaking) | 352 | 352 | 33 |
| `playlist-movies.m3u` | Movies | 502 | 502 | 10 |
| `playlist-series.m3u` | Series (TV shows) | 347 | 347 | 14 |
| `playlist-sports.m3u` | Sports | 347 | 347 | 9 |
| `playlist-international.m3u` | International (everything outside Brazil) | 7576 | 7576 | 87 |
| `playlist-all.m3u` | Everything, including unverified and unavailable | 12698 | 18652 | 101 |

## Known limitations

- Results from 2 observation points (local-br, github-us) are reported separately and **do not add up**: the same stream can be WORKING at one and GEO_BLOCKED at another.
- 3611 channels have never been checked. The per-run cap is `validation.maxChecksPerRun` = 1200; coverage grows each round.
- Measured guide coverage: 966 of 7873 channels in the main playlist (6907 without a guide). Measured, with no rounding up.
- 9269 channels are served over HLS. ffprobe does not open the subtitle variant playlist, so **absence of a subtitle track does not prove absence of subtitles** on those channels.
- No playlist performs automatic failover. Alternative streams are kept in `data/channels.json`, but switching streams is up to the player: the project neither implements nor has tested failover, so it does not claim one exists.
- Nothing here circumvents DRM, authentication, paywalls or geoblocking. `GEO_BLOCKED` is only a diagnostic label, based on HTTP 451 or explicit text in the response.
- 2282 streams have no channel metadata in the source. They stay out of the validated playlists and appear only in `playlist-all.m3u`, because classifying by channel name would be guessing.
