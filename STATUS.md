# Status dashboard

Generated at **2026-12-02T02:43:35.832Z**.

## Discovery

| Metric | Value |
| --- | --- |
| Channels discovered | 12771 |
| Streams discovered (unique URLs) | 18872 |
| Duplicate URLs collapsed | 11478 |
| Channels with no metadata in the source | 2289 |

## Validation

A validation result depends on where the probe runs. The GitHub Actions runner sits in the United States and sees different availability than a machine in Brazil. **Numbers from different observation points do not add up.**

| Status | github-us | local-br |
| --- | --- | --- |
| WORKING | 11041 | 2271 |
| UNSTABLE | 489 | 79 |
| OFFLINE | 3956 | 1038 |
| TIMEOUT | 344 | 195 |
| GEO_BLOCKED | 18 | 0 |
| AUTH_REQUIRED | 33 | 20 |
| UNSUPPORTED | 738 | 140 |
| UNKNOWN | 0 | 0 |

| Observation point | Last run | Checked | Eligible | Fresh (skipped) |
| --- | --- | --- | --- | --- |

## Status per channel

A channel's status is the best among its streams. `UNKNOWN` dominates because each run checks at most `validation.maxChecksPerRun` streams, and a channel with any stream not yet checked counts as unknown, not as unavailable.

| Status | Channels |
| --- | --- |
| WORKING | 8425 |
| UNSTABLE | 299 |
| OFFLINE | 0 |
| TIMEOUT | 216 |
| GEO_BLOCKED | 0 |
| AUTH_REQUIRED | 0 |
| UNSUPPORTED | 0 |
| UNKNOWN | 3760 |

## Published channels

These are the channels that enter the validated playlists: eligible **and** carrying metadata in the source. A stream with no channel metadata is never published, so it is not counted here — there were 957 such streams in this run, and they appear only in `playlist-all.m3u`.

| Metric | Value |
| --- | --- |
| Channels published in the main playlist | 7767 |
| Of those, status WORKING | 7486 |
| Of those, unstable | 281 |
| Brazilian channels | 296 |
| International channels | 7471 |
| With an alternative stream kept | 2384 |
| With guide coverage | 915 |
| With **verified** Portuguese audio | 55 |
| With **verified** subtitles | 1234 |
| With unreliable subtitle detection (HLS) | 7615 |

### By country group

| Group | Published channels |
| --- | --- |
| OTHER | 4372 |
| LATAM | 1303 |
| US | 1257 |
| BR | 296 |
| ES | 209 |
| UK | 157 |
| INT | 132 |
| PT | 41 |

### By category

| Category | Published channels |
| --- | --- |
| Geral | 2831 |
| Notícias | 830 |
| Cultura | 703 |
| Entretenimento | 688 |
| Música | 603 |
| Filmes | 482 |
| Variedades | 380 |
| Infantil | 315 |
| Séries | 298 |
| Esportes | 295 |
| Documentários | 167 |
| Educação | 119 |
| Animação | 56 |

## Programme guide

| Metric | Value |
| --- | --- |
| Channels requested from the guide | 7767 |
| Channels with a guide | 915 |
| Measured coverage | 11.78% |
| Programmes in the guide | 37570 |
| Horizon | 72 h |
| Channels without a guide | 6852 |

### Per-channel slices

A short guide in JSON, one file per channel, for consumers that do not parse XMLTV. Times are **epoch seconds, UTC**. The index publishes the ready-made file name, so a consumer never has to reproduce any `tvg-id` transformation.

| Metric | Value |
| --- | --- |
| Files | 914 |
| Programmes | 26504 |
| Window | 24 h |
| Total size | 6171.9 KB |
| Largest file | 54.5 KB |
| Index | `https://raw.githubusercontent.com/melocalex/lighteye/main/docs/epg/index.json` |

iptv-org's guide coverage is partial by nature. The number above is the **measured** one, with no rounding up. The full list of channels without a guide is in `data/epg-coverage.json`.

### Guide sources

| Source | Kind | OK | Channels requested | Channels with a guide | Programmes | Note |
| --- | --- | --- | --- | --- | --- | --- |
| mi.tv | grabber | yes | 206 | 191 | 11842 | - |
| meuguia.tv | grabber | yes | 33 | 0 | 0 | - |
| meo.pt | grabber | yes | 52 | 52 | 2652 | - |
| nostv.pt | grabber | yes | 39 | 25 | 909 | - |
| gatotv.com | grabber | yes | 123 | 110 | 3863 | - |
| pluto.tv | grabber | yes | 400 | 388 | 12108 | - |
| kanya-us | published | yes | n/a | 318 | 6196 | - |
| kanya-ke | published | yes | n/a | 0 | 0 | - |

## Playlists

| File | Contents | Channels | Entries | Sections |
| --- | --- | --- | --- | --- |
| `playlist.m3u` | Main (all sections, validated) | 7767 | 7767 | 100 |
| `playlist-br.m3u` | Brazil | 296 | 296 | 13 |
| `playlist-pt.m3u` | Portuguese (PT + Portuguese-speaking) | 354 | 354 | 33 |
| `playlist-movies.m3u` | Movies | 484 | 484 | 10 |
| `playlist-series.m3u` | Series (TV shows) | 340 | 340 | 14 |
| `playlist-sports.m3u` | Sports | 297 | 297 | 9 |
| `playlist-international.m3u` | International (everything outside Brazil) | 7471 | 7471 | 87 |
| `playlist-all.m3u` | Everything, including unverified and unavailable | 12700 | 18773 | 101 |

## Known limitations

- Results from 2 observation points (local-br, github-us) are reported separately and **do not add up**: the same stream can be WORKING at one and GEO_BLOCKED at another.
- 3760 channels have never been checked. The per-run cap is `validation.maxChecksPerRun` = 1200; coverage grows each round.
- Measured guide coverage: 915 of 7767 channels in the main playlist (6852 without a guide). Measured, with no rounding up.
- 8981 channels are served over HLS. ffprobe does not open the subtitle variant playlist, so **absence of a subtitle track does not prove absence of subtitles** on those channels.
- No playlist performs automatic failover. Alternative streams are kept in `data/channels.json`, but switching streams is up to the player: the project neither implements nor has tested failover, so it does not claim one exists.
- Nothing here circumvents DRM, authentication, paywalls or geoblocking. `GEO_BLOCKED` is only a diagnostic label, based on HTTP 451 or explicit text in the response.
- 2289 streams have no channel metadata in the source. They stay out of the validated playlists and appear only in `playlist-all.m3u`, because classifying by channel name would be guessing.
