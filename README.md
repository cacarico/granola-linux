# granola-linux

`granola-linux` installs [Granola](https://www.granola.ai), the AI meeting
notepad, on a Linux desktop. Granola publishes builds for macOS and Windows
only. Its macOS disk image, however, is an Electron bundle: the app itself is
JavaScript, and the only parts tied to macOS are the Electron runtime it is
packed with and one native SQLite module. This script downloads that image
from Granola's own release endpoint, pairs the JavaScript with the Linux
Electron release of the same version, builds Granola's variant of its SQLite
module for Linux, applies a few small fixes, and installs the result
under your home directory with a desktop entry and a launcher.

This is an unofficial compatibility project. It is not affiliated with
Granola and it redistributes none of Granola's files: every install fetches
the image from Granola, and you sign in with your own account.

## Install

Requirements: x86-64 Linux, `curl`, `python3` 3.9 or newer, `node` 22.22.2
or a later 22, 24.15.0 or a later 24, or 26 and newer, `npm`, `make`, and
`g++` 11 or newer. The Python and Node versions are what the pinned node-gyp
needs to build the native module, and the script checks them before it
starts. Reading the disk image needs 7-Zip 21.02 or newer (the
`7zip` package on Arch, Debian 13 and Ubuntu 24.04 or later). Without one,
the script fetches the static build from 7-zip.org and checks it against a
checksum pinned in the script. The `p7zip` most distributions still ship
cannot read the image's compression.

```sh
git clone https://github.com/cacarico/granola-linux
cd granola-linux
make install DRY_RUN=1   # prints what would happen, changes nothing
make install             # installs the current release
```

Start Granola from the application menu or with `~/.local/bin/granola`.
Sign-in opens in your browser and returns to the app through a `granola://`
link; the install registers the handler for it.

## Supported releases

The release Granola currently serves is installed by default, but the SQLite
module ties each release to what this script knows how to build. Tested:

| Granola | Electron | better-sqlite3-multiple-ciphers | module source            |
| ------- | -------- | ------------------------------- | ------------------------ |
| 7.934.2 | 45.6.1   | 13.2.0                          | npm release, patched     |
| 7.668.3 | 44.4.2   | 12.9.0                          | Granola's, from the image |

A release whose image carries the module's source builds from it. One that
does not must ship the module version pinned in the script (13.2.0). For
anything else the install stops before downloading Electron, names the
module version it found, and suggests `--version` with a tested release.

## Day to day

- `make status` shows the installed version and whether Granola has released
  a newer one.
- `make install` again updates. It stops early when the installed version is
  current; `./granola-linux install --force` rebuilds it anyway.
- `./granola-linux install --version 7.668.3` installs a specific release, and
  `--dmg FILE` builds from an image you already have.
- `make uninstall` removes the app and keeps your notes.
  `./granola-linux uninstall --purge` removes Granola's data too.

Everything is written as your user: the app under
`~/.local/share/granola-linux`, downloads under `~/.cache/granola-linux`, and
Granola's own data under `~/.config/Granola`, where the official app keeps it.
The `GRANOLA_LINUX_HOME`, `GRANOLA_LINUX_CACHE` and `GRANOLA_LINUX_BIN_DIR`
variables move the install root, the download cache and the launcher link.

## What to expect

Granola runs as the real app, not a development build: notes, sync, the AI
features, search and sign-in behave as they do on macOS, and the local
database is encrypted the same way. Microphone recording and transcription
work. The app runs natively on Wayland as well as X11, including the floating
meeting indicator, which on an unpatched build aborts the whole app under
Wayland.

Some things are different from the macOS build:

- Capture of the other side of a call. On macOS Granola taps system audio
  through Core Audio. The Linux runtime has no such path, so the launcher
  turns on Chromium's PipeWire capturer and the app records what the desktop
  portal offers it.
- Granola's auto-update is off. The installed version is pinned; `make
  status` tells you when a new release is out and `make install` brings it
  in.
- Features that call macOS frameworks directly, such as the Apple Calendar
  integration, do not exist on Linux. Google and Microsoft calendars are
  unaffected because they are handled on Granola's servers.
- System-wide keyboard shortcuts have not been tested here. Electron
  registers them through the window system, and Wayland compositors do not
  offer that to applications.

## Under the hood

Every step has a comment in the script that says what breaks without it,
so the conversion can be redone by hand from the comments alone. In outline:

**The image.** Granola's download page serves a small stub that fetches the
app at first launch on macOS, which is useless here. The script follows
Granola's release endpoint to the full image instead, and refuses the stub
with an explanation if one is passed with `--dmg`. The Electron version and
the app version are read from the image's property lists.

**The runtime.** The Linux build of that exact Electron version comes from
Electron's GitHub releases and is verified against the `SHASUMS256.txt`
published beside it. The app archive, its unpacked native modules and the
icons are copied from the image into the runtime; the macOS binaries stay
behind, since the app only loads them on macOS. The Electron binary is
renamed `granola`, because an Electron binary called `electron` reports the
app as unpackaged and Granola then runs with developer tooling and a "Not
packaged" tray menu.

**The SQLite module.** Granola's local database goes through
`better-sqlite3-multiple-ciphers`, built with two changes no published build
has:

- `Database.updateHook(fn)`, a binding of SQLite's `sqlite3_update_hook`.
  Granola's SQLite worker uses it to learn which tables a write touched, and
  refreshes what shows them.
- The compile option `SQLITE_ENABLE_BYTECODE_VTAB`, SQLite's own code for the
  `tables_used()` function, which Granola's renderer queries to track which
  tables a query depends on.

Granola 7.668.3 and earlier ship the module's patched C++ source in the
image, with only `binding.gyp` missing; the script builds that source, taking
`binding.gyp` from npm's release of the same version. From the move to
module 13.x (Granola 7.934.2 has 13.2.0), the image holds only the compiled
macOS binary, so the earlier script stopped with
`gyp: deps/common.gypi not found`. For such images the script now downloads
npm's 13.2.0 release and `node-addon-api`, checks both against SHA-256 sums
pinned in the script, removes the release's prebuilt binaries, and applies
the two changes (`patch_sqlite_source`). The `updateHook` code is written
for this project against the 13.x Node-API source. It follows the
implementation in the 12.9.0 source that Granola 7.668.3's image carries, and
it is not Granola's own 13.x source, which is not published. The script's
comments record the one place it deliberately differs.

Either way the module is compiled against the Electron headers for the
installed runtime, with the newest `g++` of version 11 or later on the
system. `better-sqlite3-multiple-ciphers` is MIT-licensed; its licence file
ships with it inside the app.

**The patches.**

- The platform label. Granola's API returns an error for `platform=linux`,
  which blocks sign-in. The app's fallback for unknown platforms is rewritten
  to say `Windows`, with the same byte length, since the archive header
  records every file's offset. This is what the API sees, so Granola's own
  device list may show the install as Windows.
- The echo-cancellation notice. Granola cancels echo through Core Audio on
  macOS and treats every other platform as Windows, so the transcript view
  would say the feature is in beta on Windows. The notice stays, since it is
  true here as well, and names Linux instead.
- The click-and-drag module. The meeting indicator window is moved with a
  native module whose Linux build calls Xlib. Under Wayland that aborts the
  process. Its entry point is replaced with one that uses the native module on
  X11 and does nothing on Wayland.
- The tray icons. The macOS tray images are black template shapes that only
  macOS tints; on a dark Linux panel they are invisible. The coloured app icon
  takes their place.

**The safety net.** The rebuilt module and the drag stub are run inside the
installed Electron, in a worker thread as Granola runs its database, before
anything is installed. The test checks that the module is an x86-64 ELF
object that loads; that its SQLite has the same source ID and the same
compile options as Granola's own macOS binary in the image; that every
native method the image's JavaScript calls exists; that an old SQLCipher
database is rekeyed to AEGIS or ChaCha20 the way Granola does it and stays
encrypted on disk; that `updateHook` reports inserts, updates and deletes
with their table, can be removed, and fails the statement when the hook
throws; and that `tables_used()` runs Granola's own dependency query. It then
calls the drag stub under a Wayland display. A module built without
Granola's changes fails the first of these checks that it reaches, for
example `compile options differ from Granola's binary: missing
ENABLE_BYTECODE_VTAB`. Only then is the new app swapped into place, so a failed build never
replaces a working one. If the system restricts unprivileged user namespaces,
which Chromium's sandbox needs, the script prints the root command that
enables the setuid sandbox helper rather than running anything as root.

## Testing a build

To try a change without touching a working install, point the install, the
cache and the launcher link at a scratch directory:

```sh
d=$(mktemp -d)
GRANOLA_LINUX_HOME=$d/home GRANOLA_LINUX_CACHE=$d/cache GRANOLA_LINUX_BIN_DIR=$d/bin \
  XDG_DATA_HOME=$d/data XDG_CONFIG_HOME=$d/config ./granola-linux install
```

The build log is in `$d/cache/work/build.log` if the build fails, and the
smoke test prints each check as it passes.

## Safety and terms

The script is one file; read it before running it. It never runs as root. It
downloads from Granola's release host, Electron's GitHub releases,
electronjs.org, the npm registry and, when needed, 7-zip.org. Every download
except Granola's own image is checked against a published or pinned checksum;
Granola publishes none for its image.

Granola's terms of use forbid reverse engineering its software. This project
changes one string and one module's entry point in a copy you downloaded
yourself, and builds the open-source SQLite module it uses with the two
changes described above. Whether that is acceptable to you is your decision.

## Acknowledgements

Running the macOS bundle on the Linux Electron runtime, patching the platform
label and rebuilding the SQLite module from the sources in the image was
worked out and documented by
[tirtha4/Granola-for-Linux](https://github.com/tirtha4/Granola-for-Linux).
The stub-installer check, checksum verification of the Electron download,
the binary rename and the Wayland fix for the click-and-drag module were
first proposed in that repository's pull requests by regrog, jason-c-dev and
shawnyeager. This project is a fresh implementation of those ideas and shares
no code with them.

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
