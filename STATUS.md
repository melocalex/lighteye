# Status dashboard

Generated at **2027-01-01T15:03:53.150Z**.

## Discovery

| Metric | Value |
| --- | --- |
| Channels discovered | 12487 |
| Streams discovered (unique URLs) | 18330 |
| Duplicate URLs collapsed | 11211 |
| Channels with no metadata in the source | 2271 |

## Validation

A validation result depends on where the probe runs. The GitHub Actions runner sits in the United States and sees different availability than a machine in Brazil. **Numbers from different observation points do not add up.**

| Status | github-us | local-br |
| --- | --- | --- |
| WORKING | 10325 | 2147 |
| UNSTABLE | 794 | 79 |
| OFFLINE | 3827 | 904 |
| TIMEOUT | 393 | 191 |
| GEO_BLOCKED | 19 | 0 |
| AUTH_REQUIRED | 41 | 20 |
| UNSUPPORTED | 752 | 133 |
| UNKNOWN | 0 | 0 |

| Observation point | Last run | Checked | Eligible | Fresh (skipped) |
| --- | --- | --- | --- | --- |

## Status per channel

A channel's status is the best among its streams. `UNKNOWN` dominates because each run checks at most `validation.maxChecksPerRun` streams, and a channel with any stream not yet checked counts as unknown, not as unavailable.

| Status | Channels |
| --- | --- |
| WORKING | 8053 |
| UNSTABLE | 484 |
| OFFLINE | 0 |
| TIMEOUT | 245 |
| GEO_BLOCKED | 0 |
| AUTH_REQUIRED | 0 |
| UNSUPPORTED | 0 |
| UNKNOWN | 3649 |

## Published channels

These are the channels that enter the validated playlists: eligible **and** carrying metadata in the source. A stream with no channel metadata is never published, so it is not counted here — there were 971 such streams in this run, and they appear only in `playlist-all.m3u`.

| Metric | Value |
| --- | --- |
| Channels published in the main playlist | 7566 |
| Of those, status WORKING | 7100 |
| Of those, unstable | 466 |
| Brazilian channels | 291 |
| International channels | 7275 |
| With an alternative stream kept | 2222 |
| With guide coverage | 914 |
| With **verified** Portuguese audio | 51 |
| With **verified** subtitles | 1161 |
| With unreliable subtitle detection (HLS) | 7444 |

### By country group

| Group | Published channels |
| --- | --- |
| OTHER | 4074 |
| LATAM | 1335 |
| US | 1234 |
| BR | 291 |
| ES | 231 |
| UK | 194 |
| INT | 168 |
| PT | 39 |

### By category

| Category | Published channels |
| --- | --- |
| Geral | 2765 |
| Notícias | 815 |
| Cultura | 714 |
| Entretenimento | 697 |
| Música | 577 |
| Filmes | 464 |
| Variedades | 367 |
| Infantil | 293 |
| Séries | 286 |
| Esportes | 261 |
| Documentários | 153 |
| Educação | 114 |
| Animação | 60 |

## Programme guide

| Metric | Value |
| --- | --- |
| Channels requested from the guide | 7566 |
| Channels with a guide | 914 |
| Measured coverage | 12.08% |
| Programmes in the guide | 36894 |
| Horizon | 72 h |
| Channels without a guide | 6652 |

### Per-channel slices

A short guide in JSON, one file per channel, for consumers that do not parse XMLTV. Times are **epoch seconds, UTC**. The index publishes the ready-made file name, so a consumer never has to reproduce any `tvg-id` transformation.

| Metric | Value |
| --- | --- |
| Files | 914 |
| Programmes | 28326 |
| Window | 24 h |
| Total size | 6559.9 KB |
| Largest file | 70.7 KB |
| Index | `https://raw.githubusercontent.com/melocalex/lighteye/main/docs/epg/index.json` |

iptv-org's guide coverage is partial by nature. The number above is the **measured** one, with no rounding up. The full list of channels without a guide is in `data/epg-coverage.json`.

### Guide sources

| Source | Kind | OK | Channels requested | Channels with a guide | Programmes | Note |
| --- | --- | --- | --- | --- | --- | --- |
| mi.tv | grabber | yes | 220 | 204 | 9548 | - |
| meuguia.tv | grabber | yes | 35 | 0 | 0 | - |
| meo.pt | grabber | yes | 48 | 47 | 1520 | - |
| nostv.pt | grabber | yes | 34 | 22 | 299 | - |
| gatotv.com | grabber | yes | 138 | 130 | 4127 | - |
| pluto.tv | grabber | yes | 400 | 383 | 12414 | - |
| kanya-us | published | yes | n/a | 322 | 8986 | - |
| kanya-ke | published | yes | n/a | 0 | 0 | - |

## Playlists

| File | Contents | Channels | Entries | Sections |
| --- | --- | --- | --- | --- |
| `playlist.m3u` | Main (all sections, validated) | 7566 | 7566 | 100 |
| `playlist-br.m3u` | Brazil | 291 | 291 | 13 |
| `playlist-pt.m3u` | Portuguese (PT + Portuguese-speaking) | 345 | 345 | 31 |
| `playlist-movies.m3u` | Movies | 466 | 466 | 10 |
| `playlist-series.m3u` | Series (TV shows) | 323 | 323 | 15 |
| `playlist-sports.m3u` | Sports | 264 | 264 | 9 |
| `playlist-international.m3u` | International (everything outside Brazil) | 7275 | 7275 | 87 |
| `playlist-all.m3u` | Everything, including unverified and unavailable | 12431 | 18264 | 100 |

## Known limitations

- Results from 2 observation points (local-br, github-us) are reported separately and **do not add up**: the same stream can be WORKING at one and GEO_BLOCKED at another.
- 3649 channels have never been checked. The per-run cap is `validation.maxChecksPerRun` = 1200; coverage grows each round.
- Measured guide coverage: 914 of 7566 channels in the main playlist (6652 without a guide). Measured, with no rounding up.
- 9051 channels are served over HLS. ffprobe does not open the subtitle variant playlist, so **absence of a subtitle track does not prove absence of subtitles** on those channels.
- No playlist performs automatic failover. Alternative streams are kept in `data/channels.json`, but switching streams is up to the player: the project neither implements nor has tested failover, so it does not claim one exists.
- Nothing here circumvents DRM, authentication, paywalls or geoblocking. `GEO_BLOCKED` is only a diagnostic label, based on HTTP 451 or explicit text in the response.
- 2271 streams have no channel metadata in the source. They stay out of the validated playlists and appear only in `playlist-all.m3u`, because classifying by channel name would be guessing.
