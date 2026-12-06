# Status dashboard

Generated at **2026-12-06T15:45:42.680Z**.

## Discovery

| Metric | Value |
| --- | --- |
| Channels discovered | 12836 |
| Streams discovered (unique URLs) | 19266 |
| Duplicate URLs collapsed | 11549 |
| Channels with no metadata in the source | 2292 |

## Validation

A validation result depends on where the probe runs. The GitHub Actions runner sits in the United States and sees different availability than a machine in Brazil. **Numbers from different observation points do not add up.**

| Status | github-us | local-br |
| --- | --- | --- |
| WORKING | 11260 | 2268 |
| UNSTABLE | 507 | 79 |
| OFFLINE | 4089 | 1035 |
| TIMEOUT | 347 | 195 |
| GEO_BLOCKED | 18 | 0 |
| AUTH_REQUIRED | 40 | 20 |
| UNSUPPORTED | 748 | 140 |
| UNKNOWN | 0 | 0 |

| Observation point | Last run | Checked | Eligible | Fresh (skipped) |
| --- | --- | --- | --- | --- |

## Status per channel

A channel's status is the best among its streams. `UNKNOWN` dominates because each run checks at most `validation.maxChecksPerRun` streams, and a channel with any stream not yet checked counts as unknown, not as unavailable.

| Status | Channels |
| --- | --- |
| WORKING | 8448 |
| UNSTABLE | 294 |
| OFFLINE | 0 |
| TIMEOUT | 225 |
| GEO_BLOCKED | 0 |
| AUTH_REQUIRED | 0 |
| UNSUPPORTED | 0 |
| UNKNOWN | 3797 |

## Published channels

These are the channels that enter the validated playlists: eligible **and** carrying metadata in the source. A stream with no channel metadata is never published, so it is not counted here — there were 957 such streams in this run, and they appear only in `playlist-all.m3u`.

| Metric | Value |
| --- | --- |
| Channels published in the main playlist | 7785 |
| Of those, status WORKING | 7509 |
| Of those, unstable | 276 |
| Brazilian channels | 293 |
| International channels | 7492 |
| With an alternative stream kept | 2414 |
| With guide coverage | 920 |
| With **verified** Portuguese audio | 57 |
| With **verified** subtitles | 1235 |
| With unreliable subtitle detection (HLS) | 7635 |

### By country group

| Group | Published channels |
| --- | --- |
| OTHER | 4358 |
| LATAM | 1320 |
| US | 1273 |
| BR | 293 |
| ES | 215 |
| UK | 157 |
| INT | 130 |
| PT | 39 |

### By category

| Category | Published channels |
| --- | --- |
| Geral | 2843 |
| Notícias | 835 |
| Cultura | 708 |
| Entretenimento | 694 |
| Música | 608 |
| Filmes | 467 |
| Variedades | 383 |
| Infantil | 305 |
| Séries | 301 |
| Esportes | 298 |
| Documentários | 162 |
| Educação | 119 |
| Animação | 62 |

## Programme guide

| Metric | Value |
| --- | --- |
| Channels requested from the guide | 7785 |
| Channels with a guide | 920 |
| Measured coverage | 11.82% |
| Programmes in the guide | 37189 |
| Horizon | 72 h |
| Channels without a guide | 6865 |

### Per-channel slices

A short guide in JSON, one file per channel, for consumers that do not parse XMLTV. Times are **epoch seconds, UTC**. The index publishes the ready-made file name, so a consumer never has to reproduce any `tvg-id` transformation.

| Metric | Value |
| --- | --- |
| Files | 920 |
| Programmes | 28861 |
| Window | 24 h |
| Total size | 6625.3 KB |
| Largest file | 69.6 KB |
| Index | `https://raw.githubusercontent.com/melocalex/lighteye/main/docs/epg/index.json` |

iptv-org's guide coverage is partial by nature. The number above is the **measured** one, with no rounding up. The full list of channels without a guide is in `data/epg-coverage.json`.

### Guide sources

| Source | Kind | OK | Channels requested | Channels with a guide | Programmes | Note |
| --- | --- | --- | --- | --- | --- | --- |
| mi.tv | grabber | yes | 208 | 193 | 9364 | - |
| meuguia.tv | grabber | yes | 33 | 0 | 0 | - |
| meo.pt | grabber | yes | 50 | 50 | 1725 | - |
| nostv.pt | grabber | yes | 36 | 27 | 704 | - |
| gatotv.com | grabber | yes | 122 | 121 | 4271 | - |
| pluto.tv | grabber | yes | 400 | 388 | 12012 | - |
| kanya-us | published | yes | n/a | 328 | 9113 | - |
| kanya-ke | published | yes | n/a | 0 | 0 | - |

## Playlists

| File | Contents | Channels | Entries | Sections |
| --- | --- | --- | --- | --- |
| `playlist.m3u` | Main (all sections, validated) | 7785 | 7785 | 100 |
| `playlist-br.m3u` | Brazil | 293 | 293 | 13 |
| `playlist-pt.m3u` | Portuguese (PT + Portuguese-speaking) | 349 | 349 | 33 |
| `playlist-movies.m3u` | Movies | 469 | 469 | 10 |
| `playlist-series.m3u` | Series (TV shows) | 342 | 342 | 14 |
| `playlist-sports.m3u` | Sports | 300 | 300 | 9 |
| `playlist-international.m3u` | International (everything outside Brazil) | 7492 | 7492 | 87 |
| `playlist-all.m3u` | Everything, including unverified and unavailable | 12764 | 19166 | 101 |

## Known limitations

- Results from 2 observation points (local-br, github-us) are reported separately and **do not add up**: the same stream can be WORKING at one and GEO_BLOCKED at another.
- 3797 channels have never been checked. The per-run cap is `validation.maxChecksPerRun` = 1200; coverage grows each round.
- Measured guide coverage: 920 of 7785 channels in the main playlist (6865 without a guide). Measured, with no rounding up.
- 9063 channels are served over HLS. ffprobe does not open the subtitle variant playlist, so **absence of a subtitle track does not prove absence of subtitles** on those channels.
- No playlist performs automatic failover. Alternative streams are kept in `data/channels.json`, but switching streams is up to the player: the project neither implements nor has tested failover, so it does not claim one exists.
- Nothing here circumvents DRM, authentication, paywalls or geoblocking. `GEO_BLOCKED` is only a diagnostic label, based on HTTP 451 or explicit text in the response.
- 2292 streams have no channel metadata in the source. They stay out of the validated playlists and appear only in `playlist-all.m3u`, because classifying by channel name would be guessing.
