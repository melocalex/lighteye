# Status dashboard

Generated at **2026-12-20T12:13:28.588Z**.

## Discovery

| Metric | Value |
| --- | --- |
| Channels discovered | 12824 |
| Streams discovered (unique URLs) | 18969 |
| Duplicate URLs collapsed | 11517 |
| Channels with no metadata in the source | 2299 |

## Validation

A validation result depends on where the probe runs. The GitHub Actions runner sits in the United States and sees different availability than a machine in Brazil. **Numbers from different observation points do not add up.**

| Status | github-us | local-br |
| --- | --- | --- |
| WORKING | 11110 | 2173 |
| UNSTABLE | 631 | 79 |
| OFFLINE | 3837 | 993 |
| TIMEOUT | 384 | 196 |
| GEO_BLOCKED | 19 | 0 |
| AUTH_REQUIRED | 40 | 20 |
| UNSUPPORTED | 726 | 140 |
| UNKNOWN | 0 | 0 |

| Observation point | Last run | Checked | Eligible | Fresh (skipped) |
| --- | --- | --- | --- | --- |

## Status per channel

A channel's status is the best among its streams. `UNKNOWN` dominates because each run checks at most `validation.maxChecksPerRun` streams, and a channel with any stream not yet checked counts as unknown, not as unavailable.

| Status | Channels |
| --- | --- |
| WORKING | 8429 |
| UNSTABLE | 394 |
| OFFLINE | 0 |
| TIMEOUT | 240 |
| GEO_BLOCKED | 0 |
| AUTH_REQUIRED | 0 |
| UNSUPPORTED | 0 |
| UNKNOWN | 3701 |

## Published channels

These are the channels that enter the validated playlists: eligible **and** carrying metadata in the source. A stream with no channel metadata is never published, so it is not counted here — there were 976 such streams in this run, and they appear only in `playlist-all.m3u`.

| Metric | Value |
| --- | --- |
| Channels published in the main playlist | 7847 |
| Of those, status WORKING | 7471 |
| Of those, unstable | 376 |
| Brazilian channels | 303 |
| International channels | 7544 |
| With an alternative stream kept | 2298 |
| With guide coverage | 937 |
| With **verified** Portuguese audio | 58 |
| With **verified** subtitles | 1207 |
| With unreliable subtitle detection (HLS) | 7709 |

### By country group

| Group | Published channels |
| --- | --- |
| OTHER | 4322 |
| LATAM | 1349 |
| US | 1269 |
| BR | 303 |
| ES | 237 |
| UK | 176 |
| INT | 152 |
| PT | 39 |

### By category

| Category | Published channels |
| --- | --- |
| Geral | 2831 |
| Notícias | 837 |
| Entretenimento | 724 |
| Cultura | 700 |
| Música | 588 |
| Filmes | 497 |
| Variedades | 377 |
| Esportes | 329 |
| Infantil | 312 |
| Séries | 308 |
| Documentários | 164 |
| Educação | 115 |
| Animação | 65 |

## Programme guide

| Metric | Value |
| --- | --- |
| Channels requested from the guide | 7847 |
| Channels with a guide | 937 |
| Measured coverage | 11.94% |
| Programmes in the guide | 40901 |
| Horizon | 72 h |
| Channels without a guide | 6910 |

### Per-channel slices

A short guide in JSON, one file per channel, for consumers that do not parse XMLTV. Times are **epoch seconds, UTC**. The index publishes the ready-made file name, so a consumer never has to reproduce any `tvg-id` transformation.

| Metric | Value |
| --- | --- |
| Files | 937 |
| Programmes | 29614 |
| Window | 24 h |
| Total size | 6776.2 KB |
| Largest file | 72.3 KB |
| Index | `https://raw.githubusercontent.com/melocalex/lighteye/main/docs/epg/index.json` |

iptv-org's guide coverage is partial by nature. The number above is the **measured** one, with no rounding up. The full list of channels without a guide is in `data/epg-coverage.json`.

### Guide sources

| Source | Kind | OK | Channels requested | Channels with a guide | Programmes | Note |
| --- | --- | --- | --- | --- | --- | --- |
| mi.tv | grabber | yes | 214 | 198 | 10321 | - |
| meuguia.tv | grabber | yes | 36 | 23 | 576 | - |
| meo.pt | grabber | yes | 52 | 50 | 1868 | - |
| nostv.pt | grabber | yes | 39 | 28 | 657 | - |
| gatotv.com | grabber | yes | 127 | 126 | 4531 | - |
| pluto.tv | grabber | yes | 400 | 388 | 12436 | - |
| kanya-us | published | yes | n/a | 334 | 10512 | - |
| kanya-ke | published | yes | n/a | 0 | 0 | - |

## Playlists

| File | Contents | Channels | Entries | Sections |
| --- | --- | --- | --- | --- |
| `playlist.m3u` | Main (all sections, validated) | 7847 | 7847 | 100 |
| `playlist-br.m3u` | Brazil | 303 | 303 | 13 |
| `playlist-pt.m3u` | Portuguese (PT + Portuguese-speaking) | 358 | 358 | 33 |
| `playlist-movies.m3u` | Movies | 499 | 499 | 10 |
| `playlist-series.m3u` | Series (TV shows) | 349 | 349 | 14 |
| `playlist-sports.m3u` | Sports | 331 | 331 | 9 |
| `playlist-international.m3u` | International (everything outside Brazil) | 7544 | 7544 | 87 |
| `playlist-all.m3u` | Everything, including unverified and unavailable | 12764 | 18890 | 101 |

## Known limitations

- Results from 2 observation points (local-br, github-us) are reported separately and **do not add up**: the same stream can be WORKING at one and GEO_BLOCKED at another.
- 3701 channels have never been checked. The per-run cap is `validation.maxChecksPerRun` = 1200; coverage grows each round.
- Measured guide coverage: 937 of 7847 channels in the main playlist (6910 without a guide). Measured, with no rounding up.
- 9239 channels are served over HLS. ffprobe does not open the subtitle variant playlist, so **absence of a subtitle track does not prove absence of subtitles** on those channels.
- No playlist performs automatic failover. Alternative streams are kept in `data/channels.json`, but switching streams is up to the player: the project neither implements nor has tested failover, so it does not claim one exists.
- Nothing here circumvents DRM, authentication, paywalls or geoblocking. `GEO_BLOCKED` is only a diagnostic label, based on HTTP 451 or explicit text in the response.
- 2299 streams have no channel metadata in the source. They stay out of the validated playlists and appear only in `playlist-all.m3u`, because classifying by channel name would be guessing.
