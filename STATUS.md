# Status dashboard

Generated at **2026-12-26T13:07:04.463Z**.

## Discovery

| Metric | Value |
| --- | --- |
| Channels discovered | 12786 |
| Streams discovered (unique URLs) | 18759 |
| Duplicate URLs collapsed | 11511 |
| Channels with no metadata in the source | 2281 |

## Validation

A validation result depends on where the probe runs. The GitHub Actions runner sits in the United States and sees different availability than a machine in Brazil. **Numbers from different observation points do not add up.**

| Status | github-us | local-br |
| --- | --- | --- |
| WORKING | 11085 | 2160 |
| UNSTABLE | 714 | 79 |
| OFFLINE | 3595 | 945 |
| TIMEOUT | 383 | 195 |
| GEO_BLOCKED | 19 | 0 |
| AUTH_REQUIRED | 36 | 20 |
| UNSUPPORTED | 728 | 137 |
| UNKNOWN | 0 | 0 |

| Observation point | Last run | Checked | Eligible | Fresh (skipped) |
| --- | --- | --- | --- | --- |

## Status per channel

A channel's status is the best among its streams. `UNKNOWN` dominates because each run checks at most `validation.maxChecksPerRun` streams, and a channel with any stream not yet checked counts as unknown, not as unavailable.

| Status | Channels |
| --- | --- |
| WORKING | 8450 |
| UNSTABLE | 434 |
| OFFLINE | 0 |
| TIMEOUT | 235 |
| GEO_BLOCKED | 0 |
| AUTH_REQUIRED | 0 |
| UNSUPPORTED | 0 |
| UNKNOWN | 3609 |

## Published channels

These are the channels that enter the validated playlists: eligible **and** carrying metadata in the source. A stream with no channel metadata is never published, so it is not counted here — there were 975 such streams in this run, and they appear only in `playlist-all.m3u`.

| Metric | Value |
| --- | --- |
| Channels published in the main playlist | 7909 |
| Of those, status WORKING | 7493 |
| Of those, unstable | 416 |
| Brazilian channels | 289 |
| International channels | 7620 |
| With an alternative stream kept | 2296 |
| With guide coverage | 974 |
| With **verified** Portuguese audio | 50 |
| With **verified** subtitles | 1201 |
| With unreliable subtitle detection (HLS) | 7782 |

### By country group

| Group | Published channels |
| --- | --- |
| OTHER | 4347 |
| LATAM | 1336 |
| US | 1300 |
| BR | 289 |
| ES | 263 |
| UK | 180 |
| INT | 155 |
| PT | 39 |

### By category

| Category | Published channels |
| --- | --- |
| Geral | 2835 |
| Notícias | 834 |
| Entretenimento | 734 |
| Cultura | 706 |
| Música | 585 |
| Filmes | 501 |
| Variedades | 381 |
| Esportes | 351 |
| Infantil | 329 |
| Séries | 307 |
| Documentários | 164 |
| Educação | 117 |
| Animação | 65 |

## Programme guide

| Metric | Value |
| --- | --- |
| Channels requested from the guide | 7909 |
| Channels with a guide | 974 |
| Measured coverage | 12.32% |
| Programmes in the guide | 40624 |
| Horizon | 72 h |
| Channels without a guide | 6935 |

### Per-channel slices

A short guide in JSON, one file per channel, for consumers that do not parse XMLTV. Times are **epoch seconds, UTC**. The index publishes the ready-made file name, so a consumer never has to reproduce any `tvg-id` transformation.

| Metric | Value |
| --- | --- |
| Files | 974 |
| Programmes | 30159 |
| Window | 24 h |
| Total size | 6877 KB |
| Largest file | 67 KB |
| Index | `https://raw.githubusercontent.com/melocalex/lighteye/main/docs/epg/index.json` |

iptv-org's guide coverage is partial by nature. The number above is the **measured** one, with no rounding up. The full list of channels without a guide is in `data/epg-coverage.json`.

### Guide sources

| Source | Kind | OK | Channels requested | Channels with a guide | Programmes | Note |
| --- | --- | --- | --- | --- | --- | --- |
| mi.tv | grabber | yes | 218 | 201 | 9762 | - |
| meuguia.tv | grabber | yes | 32 | 15 | 367 | - |
| meo.pt | grabber | yes | 52 | 50 | 1725 | - |
| nostv.pt | grabber | yes | 39 | 24 | 403 | - |
| gatotv.com | grabber | yes | 148 | 144 | 5156 | - |
| pluto.tv | grabber | yes | 400 | 387 | 12649 | - |
| kanya-us | published | yes | n/a | 356 | 10562 | - |
| kanya-ke | published | yes | n/a | 0 | 0 | - |

## Playlists

| File | Contents | Channels | Entries | Sections |
| --- | --- | --- | --- | --- |
| `playlist.m3u` | Main (all sections, validated) | 7909 | 7909 | 100 |
| `playlist-br.m3u` | Brazil | 289 | 289 | 13 |
| `playlist-pt.m3u` | Portuguese (PT + Portuguese-speaking) | 345 | 345 | 33 |
| `playlist-movies.m3u` | Movies | 504 | 504 | 11 |
| `playlist-series.m3u` | Series (TV shows) | 349 | 349 | 15 |
| `playlist-sports.m3u` | Sports | 354 | 354 | 9 |
| `playlist-international.m3u` | International (everything outside Brazil) | 7620 | 7620 | 87 |
| `playlist-all.m3u` | Everything, including unverified and unavailable | 12728 | 18683 | 101 |

## Known limitations

- Results from 2 observation points (local-br, github-us) are reported separately and **do not add up**: the same stream can be WORKING at one and GEO_BLOCKED at another.
- 3609 channels have never been checked. The per-run cap is `validation.maxChecksPerRun` = 1200; coverage grows each round.
- Measured guide coverage: 974 of 7909 channels in the main playlist (6935 without a guide). Measured, with no rounding up.
- 9301 channels are served over HLS. ffprobe does not open the subtitle variant playlist, so **absence of a subtitle track does not prove absence of subtitles** on those channels.
- No playlist performs automatic failover. Alternative streams are kept in `data/channels.json`, but switching streams is up to the player: the project neither implements nor has tested failover, so it does not claim one exists.
- Nothing here circumvents DRM, authentication, paywalls or geoblocking. `GEO_BLOCKED` is only a diagnostic label, based on HTTP 451 or explicit text in the response.
- 2281 streams have no channel metadata in the source. They stay out of the validated playlists and appear only in `playlist-all.m3u`, because classifying by channel name would be guessing.
