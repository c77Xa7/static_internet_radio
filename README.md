# STATIC is now part of Krill

> [!IMPORTANT]
> **STATIC is no longer developed.** Its radio stations, station map and saved mixes now live on in
> **[Krill](https://krillfm.cc)** ([GitHub](https://github.com/c77Xa7/krill)). There will be no new versions or
> fixes here.

**You don't need a server to use Krill.** Krill can also manage your own music library, and only that part needs a
server. Without one, the Krill apps are what STATIC was: one place for your radio stations and DJ mixes, with new
releases too. Choose **Go on without a server** when the app opens. There is no account to make, and your stations and
mixes stay on your device.

| | Without a server | With your own Krill server |
|---|---|---|
| Radio stations, on a list, grid or map | Yes | Yes |
| Saved mixes | Yes | Yes |
| New releases | Yes | Yes |
| Your own music library | No | Yes |
| The same stations and mixes on every device | No | Yes |

### Get Krill

- **Windows and Linux:** download the app from [krillfm.cc](https://krillfm.cc). It is free.
- **Android, with Android Auto:** coming to Google Play as a paid app. It isn't out yet, so keep using STATIC on your
  phone until then.

### Bring your stations and mixes along

1. In STATIC, open **Settings → Backup** and export. You get one `.zip` file.
2. In Krill, open **Settings → Import from STATIC** and choose that file.

Your stations, mixes, genres, moods and styles come along. Without a server, Krill doesn't keep pictures you uploaded
yourself, only those that come from the web.

The last version of STATIC (v1.5.1) stays on the [Releases](../../releases) page, and the code stays here under the MIT
licence. The rest of this page describes STATIC as it was.

---

## About STATIC

A side-loadable Android internet radio app for stations you actually
curate yourself — no built-in directory, no accounts, no cloud sync.
Everything lives on your device.

Built as a snappier, more personal alternative to apps like Transistor:
add stations by pasting a stream URL or searching Radio Browser, tag them
with your own genre/mood/style vocabulary, place them on a world map, and
bookmark SoundCloud/Mixcloud DJ mixes alongside them.

## Features

- **Add stations** by manual stream URL, Radio Browser name search, or
  Radio Browser genre-tag search
- **List, grid, and map views** of your station collection, with
  favourites, popularity tiers, and live-broadcast time windows
- **User-defined genre/mood/style tags** — not scraped from unreliable
  station metadata
- **Saved Mixes**: bookmark SoundCloud/Mixcloud/YouTube DJ sets with
  auto-fetched title/artist/artwork, tracklists, and share-to-app support
- **Playback**: Media3/ExoPlayer with software auto-gain (internet radio
  streams carry no loudness metadata), a configurable buffer, and a
  persistent now-playing bar with live ICY metadata
- **Sleep timer**, Android Auto support (browse and pick a station from
  the car screen, with previous/next/shuffle transport controls), and
  opt-in **Chromecast** support
- **Full-fidelity backup/restore** for both stations and mixes (own zip
  format), plus one-way import from Transistor collection exports
- **Post-brutalist Material You** visual style — raw concrete tones, one
  accent color, hard keylines instead of soft shadows

See [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md) for full architecture,
data model, and build details.

## Changelog

### v1.5.1
- **One backup for everything** — Export/Import in Settings → Backup now
  covers stations, mixes, tracklists, the full Genre/Mood/Style
  vocabularies and locally-uploaded images in a single zip. The separate
  stations-only and mixes-only export/import buttons are gone; older
  backup files still import (everything they contain is restored)
- **Fixed live broadcast hours being dropped by backups** — live times
  and the 24/7 flag never made it into exported files, so they vanished
  on any restore
- **Fixed genres importing inconsistently** — the station export query
  wasn't wrapped in a transaction, so attached genre tags could
  intermittently come back missing

### v1.5
- **Cast pre-buffering** (Settings → Cast → Pre-buffer, off by default) —
  keeps a ready-made buffer of the next 3 stations (the ones "Next" would
  play) and the next 3 random stations (the ones "Shuffle" would play), so
  casting to a Chromecast starts near-instantly instead of stalling ~15
  seconds. Uses extra data: each upcoming station is fetched a second time
  in the background, which the Settings copy warns about. The ~15s cast
  stall itself was root-caused as Icecast's burst-on-connect behaviour (the
  receiver waits until it holds ~256KB, at whatever rate the server feeds
  it) — the pre-buffer clears that appetite at LAN speed instead
- **Online/Offline indicator** — stations with user-defined broadcast hours
  now show a green/red light and ONLINE/OFFLINE on their card (24/7
  stations always show ONLINE). Offline stations are skipped by Next,
  Previous and Shuffle — only stations that are currently on-air or have
  no defined hours are picked
- **Time zone setting** (Settings → Region & time) — a searchable picker of
  every IANA zone, used to convert each station's broadcast hours from its
  own country's clock into yours when deciding Online/Offline. Defaults to
  the device's zone
- **Name search** — a new magnifier button next to Filter (joined into the
  same segmented control as the list/grid/map buttons) on the station
  list/grid/map screens and Saved Mixes. Searches station names and mix
  titles directly, and composes with the attribute filters
- **Filter search** — the Filter dialog on both stations and mixes now has
  a search field, so large genre/country/mood/style vocabularies stay
  findable
- **Reordering** (Settings → Ordering) — reorder stations and mixes with
  up/down arrows. Favourites stay pinned as their own top section (you
  reorder within it), with everything else reorderable below
- **Default startup screen** (Settings → Startup) — choose whether the app
  opens on the station list, station grid, station map, or Saved Mixes
- Map tiles switched from CARTO Voyager to standard OpenStreetMap — CARTO
  began requiring API keys for their free raster basemaps and was
  watermarking tiles with "API key required"
- Uniform vertical spacing across all Settings sections

### v1.4
- **Fixed Android Auto playing silently** — the app never actually requested
  audio focus, so the car kept its media channel closed and playback ran
  into silence until you hit mute/unmute on the head unit
- Fixed playback pausing itself at random in the car — every time you
  switched from STATIC to another screen (Maps, say), Android Auto dropped
  a browse connection that the app was treating as "you've left the car"
- Playback now genuinely stops when you unplug from Android Auto
- **Saved Mixes: YouTube support** — YouTube and youtu.be links are
  recognised as a source, get the YouTube badge, and auto-fill their
  title/artist/artwork like SoundCloud and Mixcloud
- Fixed Mixcloud mixes importing without their artwork (SoundCloud ones
  were unaffected)
- Fixed a handful of headings rendering in the wrong typeface
- Casting now tells the receiver a stream's real audio format instead of
  always claiming MP3, which was wrong for AAC/HE-AAC stations

### v1.3
- **Android Auto**: added a Random Station entry to the browse list, and
  Previous/Next/Shuffle transport buttons on the now-playing screen (also
  now show in the phone's own notification/lock screen)
- Station artwork (including manually uploaded/URL images, not just
  Radio Browser ones) now shows correctly in Android Auto's dual-app
  "now playing" card
- Fixed a rare but real bug where playback could go silent (needing a
  manual mute/unmute to recover) right as Android Auto connects — an
  ExoPlayer audio-focus-regain race during the car's audio device
  attaching
- Playback now actually stops when disconnecting from Android Auto
  (wired or wireless), instead of continuing through the phone speaker

### v1.2
- **Chromecast support**, off by default (Settings → Cast) — cast any
  station to a Chromecast or Cast-compatible speaker, with automatic
  fallback to local playback if the cast session drops
- Note: casting a live radio stream currently has a noticeable (~15s)
  delay before playback fully settles — this looks like an inherent
  limitation of casting raw, containerless radio streams to Cast
  receivers, not something fixable client-side

### v1.1
- **Android Auto**: full browsable station list from the car screen
  (previously play/pause of whatever was already loaded only) — tap
  through STATIC's media source to pick any saved station directly
- Favourited stations now sort to the top of the Android Auto list and
  show a ★ prefix
- Fixed station artwork not showing in Android Auto for manually
  uploaded images (Radio Browser–sourced images were unaffected) — the
  car's host process couldn't read this app's private local image
  storage directly, so artwork is now resolved and embedded in-app
  before being sent across

### v1.0
- First public release

## Installing

Grab the latest signed APK from the
[Releases](../../releases) page and side-load it — enable "Install
unknown apps" for whichever app you use to open the APK file.

## Building from source

Requires Android Studio (for the bundled JDK) and the Android SDK.

```
$env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"
.\gradlew.bat :app:assembleDebug --console=plain
```

Output: `app/build/outputs/apk/debug/app-debug.apk`

## Screenshots

<img width="570" height="1280" alt="screenshot 1" src="screenshots/screenshot-1.jpg" />

<img width="570" height="1280" alt="screenshot 2" src="screenshots/screenshot-2.jpg" />

<img width="570" height="1280" alt="screenshot 3" src="screenshots/screenshot-3.jpg" />

<img width="570" height="1280" alt="screenshot 4" src="screenshots/screenshot-4.jpg" />

<img width="570" height="1280" alt="screenshot 5" src="screenshots/screenshot-5.jpg" />

<img width="570" height="1280" alt="screenshot 6" src="screenshots/screenshot-6.jpg" />

## License

MIT — see [LICENSE](LICENSE).

## Support

If you find this useful, consider a [Ko-fi tip](https://ko-fi.com/W4T623HDPA) —
same link as the button in the app's Settings screen.
