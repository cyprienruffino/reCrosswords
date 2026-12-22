# reCrosswords

A crossword game for the reMarkable Paper Pro and Paper Pro Move: write
the letters in the squares with the pen. An
[AppLoad](https://github.com/asivery/rm-appload) app.

<img src="docs/screenshot.png" width="320" alt="reCrosswords on a reMarkable Paper Pro Move, with POX written in 2 Across">

Each puzzle is generated on the tablet by
[CWC](http://cwordc.sourceforge.net/), with clues from real newspaper
crosswords at three difficulties. Letters are read by a small neural
network built with [dlib](http://dlib.net/); the eraser clears a square.

## Installing

The tablet needs [xovi](https://github.com/asivery/xovi) and AppLoad.

To install the latest release from a PC, with the tablet in developer mode
and connected over USB (or replace `10.11.99.1` with its address on Wi-Fi):

```sh
curl -L https://github.com/cyprienruffino/reCrosswords/releases/latest/download/recrosswords-aarch64.tar.gz | ssh root@10.11.99.1 'tar -xzf - -C /home/root/xovi/exthome/appload/'
```

then tap **Reload** in AppLoad's menu. To update, run it again with the app
closed. SSH asks for the tablet's password, shown in its settings on the
*Copyrights and licenses* page.

Or, with [reNix](https://github.com/cyprienruffino/reNix), add the repo to
your configuration's flake inputs:

```nix
recrosswords = { url = "github:cyprienruffino/reCrosswords"; flake = false; };
```

and the app to its home-manager configuration:

```nix
remarkable.appload.apps.recrosswords.src = inputs.recrosswords;
```

## Word lists

`wordlists/` has one clue list per difficulty, built from the
[xd crossword corpus](https://xd.saul.pw/data/) by `tools/build_wordlists.py`.
Difficulty is approximated by publication: Easy comes from USA Today and
Universal, Normal from the LA Times, Newsday and CrosSynergy, Hard from the New
York Times and the Wall Street Journal.

## Building

The frontend (`ui/main.qml`) is QML, loaded by AppLoad inside xochitl; the
backend (`backend/`) generates crosswords and reads letters. It's built
with CMake; dlib is downloaded and compiled in, unless `DLIB_SOURCE_DIR`
points to an extracted dlib source tree.

Everything needed is in its dev shell, from
[reNix-devtools](https://github.com/cyprienruffino/reNix-devtools):

```sh
nix develop
```

For the Paper Pro family:

```sh
cmake -B build-rm -G Ninja -DCMAKE_TOOLCHAIN_FILE=$RM_TOOLCHAIN_FILE
cmake --build build-rm
cmake --install build-rm --prefix dist/recrosswords
rm-deploy dist/recrosswords
```

`rm-deploy` installs it in `/home/root/xovi/exthome/appload/` on the tablet
(tap Reload in AppLoad's menu to load it); `rm-logs recrosswords` follows its logs.

## Developing on a PC

The backend can generate a puzzle on its own:

```sh
cmake -B build-pc -G Ninja && cmake --build build-pc
cmake --install build-pc --prefix dist-pc/recrosswords
cd dist-pc/recrosswords && ./backend/entry --generate easy ginsberg
```

The frontend can be previewed and tested against a mock of AppLoad, which
serves `dev/fixture-puzzle.json`:

```sh
QML_XHR_ALLOW_FILE_READ=1 qml -I dev/mock dev/preview.qml
QML_XHR_ALLOW_FILE_READ=1 qmltestrunner -import dev/mock -input dev/tests
```

## Credits and licences

reCrosswords is **[sandsmark](https://github.com/sandsmark)'s
([Martin T. H. Sandsmark](https://github.com/sandsmark)) [reCrossable](https://github.com/sandsmark/recrossable)**,
written for the reMarkable 1. This repository carries it on for current
reMarkable OS, under a new name; its git history is kept, so `git log`
shows who wrote what.

It is free software under the **GNU General Public License, version 2 or
(at your option) any later version** ([LICENSE](LICENSE)), as the original is.

**Changes.** From November 2026 on, this version was modified for reMarkable
OS 3.x: the port to AppLoad (QML frontend and backend process), the pen and
eraser input, difficulty levels with clues from the xd corpus, and the build
and docs. The git history has every change.

Included, each under its own licence:

| Component | Licence |
| --- | --- |
| [CWC](http://cwordc.sourceforge.net/), the crossword compiler in `cwc/`, © Lars Christensen, Mark Longair | GPL-2.0-or-later |
| [dlib](http://dlib.net/), compiled into the backend | BSL-1.0 ([LICENSES/BSL-1.0-dlib.txt](LICENSES/BSL-1.0-dlib.txt)) |
| `dnn_introduction_ex.cpp`, dlib's example the letter recognizer was trained with | Public domain |
| Clues in `wordlists/`, from the [xd crossword corpus](https://xd.saul.pw/data/) | See the xd project |

The licence texts are also installed with the app, in its `LICENSE` and
`LICENSES/`. Thanks as well to [AppLoad](https://github.com/asivery/rm-appload)
for making apps like this possible on the Paper Pro.
