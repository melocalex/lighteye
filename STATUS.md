# Status dashboard

Generated at **2026-12-31T14:35:57.282Z**.

## Discovery

| Metric | Value |
| --- | --- |
| Channels discovered | 12478 |
| Streams discovered (unique URLs) | 18344 |
| Duplicate URLs collapsed | 11204 |
| Channels with no metadata in the source | 2271 |

## Validation

A validation result depends on where the probe runs. The GitHub Actions runner sits in the United States and sees different availability than a machine in Brazil. **Numbers from different observation points do not add up.**

| Status | github-us | local-br |
| --- | --- | --- |
| WORKING | 10384 | 2147 |
| UNSTABLE | 794 | 79 |
| OFFLINE | 3791 | 911 |
| TIMEOUT | 390 | 191 |
| GEO_BLOCKED | 19 | 0 |
| AUTH_REQUIRED | 41 | 20 |
| UNSUPPORTED | 746 | 133 |
| UNKNOWN | 0 | 0 |

| Observation point | Last run | Checked | Eligible | Fresh (skipped) |
| --- | --- | --- | --- | --- |

## Status per channel

A channel's status is the best among its streams. `UNKNOWN` dominates because each run checks at most `validation.maxChecksPerRun` streams, and a channel with any stream not yet checked counts as unknown, not as unavailable.

| Status | Channels |
| --- | --- |
| WORKING | 8077 |
| UNSTABLE | 483 |
| OFFLINE | 0 |
| TIMEOUT | 243 |
| GEO_BLOCKED | 0 |
| AUTH_REQUIRED | 0 |
| UNSUPPORTED | 0 |
| UNKNOWN | 3619 |

## Published channels

These are the channels that enter the validated playlists: eligible **and** carrying metadata in the source. A stream with no channel metadata is never published, so it is not counted here — there were 971 such streams in this run, and they appear only in `playlist-all.m3u`.

| Metric | Value |
| --- | --- |
| Channels published in the main playlist | 7589 |
| Of those, status WORKING | 7124 |
| Of those, unstable | 465 |
| Brazilian channels | 290 |
| International channels | 7299 |
| With an alternative stream kept | 2234 |
| With guide coverage | 917 |
| With **verified** Portuguese audio | 51 |
| With **verified** subtitles | 1170 |
| With unreliable subtitle detection (HLS) | 7466 |

### By country group

| Group | Published channels |
| --- | --- |
| OTHER | 4087 |
| LATAM | 1339 |
| US | 1241 |
| BR | 290 |
| ES | 232 |
| UK | 195 |
| INT | 166 |
| PT | 39 |

### By category

| Category | Published channels |
| --- | --- |
| Geral | 2767 |
| Notícias | 814 |
| Cultura | 715 |
| Entretenimento | 702 |
| Música | 583 |
| Filmes | 463 |
| Variedades | 367 |
| Infantil | 296 |
| Séries | 289 |
| Esportes | 264 |
| Documentários | 153 |
| Educação | 115 |
| Animação | 61 |

## Programme guide

| Metric | Value |
| --- | --- |
| Channels requested from the guide | 7589 |
| Channels with a guide | 917 |
| Measured coverage | 12.08% |
| Programmes in the guide | 37777 |
| Horizon | 72 h |
| Channels without a guide | 6672 |

### Per-channel slices

A short guide in JSON, one file per channel, for consumers that do not parse XMLTV. Times are **epoch seconds, UTC**. The index publishes the ready-made file name, so a consumer never has to reproduce any `tvg-id` transformation.

| Metric | Value |
| --- | --- |
| Files | 917 |
| Programmes | 29002 |
| Window | 24 h |
| Total size | 6633 KB |
| Largest file | 78.7 KB |
| Index | `https://raw.githubusercontent.com/melocalex/lighteye/main/docs/epg/index.json` |

iptv-org's guide coverage is partial by nature. The number above is the **measured** one, with no rounding up. The full list of channels without a guide is in `data/epg-coverage.json`.

### Guide sources

| Source | Kind | OK | Channels requested | Channels with a guide | Programmes | Note |
| --- | --- | --- | --- | --- | --- | --- |
| mi.tv | grabber | yes | 220 | 204 | 9863 | - |
| meuguia.tv | grabber | yes | 34 | 10 | 60 | - |
| meo.pt | grabber | yes | 48 | 47 | 1520 | - |
| nostv.pt | grabber | yes | 34 | 24 | 349 | - |
| gatotv.com | grabber | yes | 139 | 134 | 4562 | - |
| pluto.tv | grabber | yes | 400 | 385 | 12317 | - |
| kanya-us | published | yes | n/a | 324 | 9106 | - |
| kanya-ke | published | yes | n/a | 0 | 0 | - |

## Playlists

| File | Contents | Channels | Entries | Sections |
| --- | --- | --- | --- | --- |
| `playlist.m3u` | Main (all sections, validated) | 7589 | 7589 | 100 |
| `playlist-br.m3u` | Brazil | 290 | 290 | 13 |
| `playlist-pt.m3u` | Portuguese (PT + Portuguese-speaking) | 344 | 344 | 31 |
| `playlist-movies.m3u` | Movies | 465 | 465 | 10 |
| `playlist-series.m3u` | Series (TV shows) | 326 | 326 | 15 |
| `playlist-sports.m3u` | Sports | 267 | 267 | 9 |
| `playlist-international.m3u` | International (everything outside Brazil) | 7299 | 7299 | 87 |
| `playlist-all.m3u` | Everything, including unverified and unavailable | 12422 | 18278 | 100 |

## Known limitations

- Results from 2 observation points (local-br, github-us) are reported separately and **do not add up**: the same stream can be WORKING at one and GEO_BLOCKED at another.
- 3619 channels have never been checked. The per-run cap is `validation.maxChecksPerRun` = 1200; coverage grows each round.
- Measured guide coverage: 917 of 7589 channels in the main playlist (6672 without a guide). Measured, with no rounding up.
- 9050 channels are served over HLS. ffprobe does not open the subtitle variant playlist, so **absence of a subtitle track does not prove absence of subtitles** on those channels.
- No playlist performs automatic failover. Alternative streams are kept in `data/channels.json`, but switching streams is up to the player: the project neither implements nor has tested failover, so it does not claim one exists.
- Nothing here circumvents DRM, authentication, paywalls or geoblocking. `GEO_BLOCKED` is only a diagnostic label, based on HTTP 451 or explicit text in the response.
- 2271 streams have no channel metadata in the source. They stay out of the validated playlists and appear only in `playlist-all.m3u`, because classifying by channel name would be guessing.
