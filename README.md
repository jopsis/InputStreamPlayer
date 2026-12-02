# InputStream Player

A player for **your own playlists** of live TV, movies and series on iPhone,
iPad, Apple TV, Mac and Android/Google TV. In app launchers it appears as
**ISPlayer**.

**[isplayer.joplabs.app](https://isplayer.joplabs.app)** · [Español](README_es.md)

> It ships no playlists, credentials or third-party keys. It is meant for
> content you are entitled to access.

This repository is for distribution only: **verifiable releases**,
documentation, sample playlists and issues.

## Downloads

| Platform | How to install |
|---|---|
| **iPhone and iPad** | With [FlareStore](#flarestore) (recommended) or [SideStore](#sidestore): add our source and you get every version. |
| **Apple TV** | With [atvloadly](#apple-tv-atvloadly): add the source and you get every version. Or take the unsigned IPA from the [latest release](https://github.com/jopsis/InputStreamPlayer/releases/latest) and sign it with your own Apple account. |
| **Mac** (Apple Silicon) | ZIP in the [latest release](https://github.com/jopsis/InputStreamPlayer/releases/latest). Not notarized: [how to open it](docs/releases.md#apple-silicon-macs). |
| **Android and Google TV** | APK in the [latest release](https://github.com/jopsis/InputStreamPlayer/releases/latest); it updates itself afterwards. If unsure, take the *universal* one. |

Every file has its SHA-256. Detailed steps and verification:
[install guide](docs/releases.md). All versions in
[Releases](https://github.com/jopsis/InputStreamPlayer/releases).

### Our source

Both FlareStore and SideStore read the same source (AltStore format):

```
https://isplayer.joplabs.app/sidestore/apps.json
```

### FlareStore

Recommended. [FlareStore](https://flarestore.app) signs and installs apps
straight on the iPhone or iPad, without a computer.

1. Install FlareStore following its
   [iOS & iPadOS guide](https://flarestore.app/guide/ios/) (it needs a signing
   certificate; the guide explains the options).
2. In FlareStore, add a repository source and paste the URL above.
3. Install InputStream Player from that source. Turn on update notifications
   or auto-update for it in FlareStore to get every new version.

### SideStore

[![Add to SideStore](https://img.shields.io/badge/SideStore-Add%20source-14B85C)](sidestore://source?url=https%3A%2F%2Fisplayer.joplabs.app%2Fsidestore%2Fapps.json)

On the iPhone, tap the button; or in SideStore → Sources → **+** and paste the
URL above. Install [SideStore](https://docs.sidestore.io/docs/installation/install)
first (ideally with [LiveContainer](https://livecontainer.github.io/docs/installation)).

> **With LiveContainer, turn on “Fix file picker”** in the app's settings, or
> importing a playlist from a file will do nothing.
> [More detail](docs/releases.md#required-livecontainer-setting-the-file-picker).

### Apple TV (atvloadly)

In [atvloadly](https://github.com/bitxeno/atvloadly), add this AltStore source and install InputStream Player from it (it re-signs the app with your Apple ID):
`https://isplayer.joplabs.app/sidestore/apps-tvos.json`.

## What it does

- **Live TV** with a guide (XMLTV), remote-control zapping, catch-up and, on iOS and Android, a filter to show only the groups you pick.
- **Collections:** the movies and series from your lists in their own tab (it only appears when a list has them), filtered by movies or series and by group, with “Continue”, watched marks, favorites and recents.
- **Internet radio:** a **Radio** tab with a public directory of stations from all over the world (search; filter by country, language, genre, quality; favorites and recents), plus the radios in your own lists. While it plays, pick the logo, **bars**, a **spectrum** or an oscilloscope **waveform**, always showing the station and what is playing.
- **Stremio add-ons** (including **Usenet** add-ons, streamed with a built-in NNTP client) and **Trakt** lists; OpenSubtitles built in. Got a Plex server? The [Plexio](https://plexio.stream/) Stremio add-on works with it.
- **Picture in Picture** on iPhone, iPad, Mac and Android phones and tablets: keep watching in a floating window while you use other apps.
- **Lock-screen controls:** with the screen off, pause, resume or skip to the next or previous channel or station from the lock screen, the notification, headphones or the car — for TV, add-ons and radio.
- **Favorites, recents and Multiview** (up to four channels at once). Favorites — channels, movies, series and radio stations — sync across your devices.
- **One card per channel across lists** (optional, off by default): the same channel from several lists shows once and you pick the source — with its format — when you play it.
- **Your categories, your order:** reorder the groups of your lists; it is remembered on each device.
- **Optional sync** through your own Google Drive and Trakt.
- **Encrypted playlists** `.ispl`: encrypt them with the
  [web encryptor](https://isplayer.joplabs.app/encrypt/) and share only the
  address and a key.
- **Android:** ExoPlayer and mpv engines, your choice. If a video stalls because of the audio output, the app switches to a compatible audio mode by itself.
- **English and Spanish** interface: it follows the system language (English if
  yours isn't available) and can be changed in Preferences.

More information and screenshots on the [website](https://isplayer.joplabs.app/).

## Formats

HLS (including SAMPLE-AES), DASH/MPD with CENC and Smooth Streaming, with
authorized ClearKey (written in the list or from a ClearKey license server);
direct MP4, MKV and TS. **M3U/M3U8**, **JSON**, OTT Navigator channel lists
(OTC) and VOD catalog lists, by address or file, and encrypted `.ispl`.
Widevine with a license server plays only on Android (ExoPlayer); FairPlay and
PlayReady are not supported.

- [Playlist format reference](docs/formatos-de-listas.md)
- Samples: [M3U](samples/inputstreamplayer.m3u) ·
  [JSON](samples/inputstreamplayer.json) ·
  [VOD catalog](samples/catalogo-vod.json)

## Mac

Two interfaces (Media center and Classic), hardware decoding, keyboard and
mouse. [Shortcuts](docs/atajos-mac.md).

## Privacy and issues

No servers of its own and no analytics: [privacy policy](privacidad.md).

Something wrong? Open an [issue](https://github.com/jopsis/InputStreamPlayer/issues)
with the version, the device and what happens, without playlists, keys or
tokens. On Android, **Settings → Preferences → Send log** prepares it already
cleaned.

This repository does not publish source code, keys or third-party material.
