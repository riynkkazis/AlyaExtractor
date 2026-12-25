# AlyaExtractor 🔥

The stream-extraction engine that powers [Alya](https://github.com/rajendra7169/alya)'s
online music playback.

## What it does

AlyaExtractor is a Java library that turns media-service pages into clean,
playable data. Given a song, album, artist, or playlist, it extracts:

- **Audio stream URLs** — resolves and deciphers the actual playable streams,
  including signature deobfuscation and throttling-parameter handling
- **Metadata** — titles, artists, albums, durations, thumbnails, view counts
- **Search results** — songs, albums, artists, playlists with suggestions
  and result paging
- **Related content** — radio-style recommendations and up-next queues
- **Comments and descriptions** — with timestamps and formatting preserved
- **Localized timestamps** — the `timeago-parser` module converts phrases like
  "3 days ago" across dozens of languages into machine-readable dates

Alya's `innertube` module calls into this library whenever a song is played:
the extractor resolves the best audio stream for the current network and device,
and hands playback a direct URL.

## Modules

| Module | Purpose |
|---|---|
| `extractor` | Core extraction: streams, search, playlists, channels, comments |
| `timeago-parser` | Multi-language relative-date parsing used by the extractor |

## Using it

The library is served through JitPack:

```kotlin
repositories {
    maven("https://jitpack.io")
}

dependencies {
    implementation("com.github.riynkkazis:AlyaExtractor:v1.0.0")
}
```

## Building

Requires JDK 11+.

```bash
./gradlew build
```

## Notes

- Extraction logic depends on the current behavior of the upstream services;
  when they change their internals, an updated release of this library may be
  required for playback to keep working.
- This library performs no playback itself — it only extracts data. Players
  such as Alya consume its output.

## Where it comes from

AlyaExtractor is not written from scratch. It is a copy of the extractor the
[Metrolist](https://github.com/MetrolistGroup/Metrolist) music app uses, which is built on
[PipePipe Extractor](https://github.com/InfinityLoop1308/PipePipeExtractor) by InfinityLoop1308,
itself a fork of [NewPipe Extractor](https://github.com/TeamNewPipe/NewPipeExtractor) by
Team NewPipe. All of them are GPL-3.0, and the original copyright notices in the
source files are kept. Thank you to everyone who built it.

## License

Free software, licensed under the GNU General Public License v3.0.
See [LICENSE](LICENSE) for the full text.
