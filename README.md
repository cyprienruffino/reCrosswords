# reCrossable

Simple crossword game for the reMarkable tablet: write letters in the squares with the pen.

<img src="docs/screenshot.png" width="320" alt="reCrossable on a reMarkable Paper Pro Move, with POX written in 2 Across">

Uses [CWC](http://cwordc.sourceforge.net/) for generating crosswords, and a
simple neural net using [dlib](http://dlib.net/) for recognising characters.

## Running on the tablet

reCrossable is an [AppLoad](https://github.com/asivery/rm-appload) application,
for reMarkable OS 3.x with xovi and AppLoad installed. It's made of:

- `ui/main.qml`: the frontend, loaded by AppLoad inside xochitl
- `backend/`: the backend process, which generates crosswords and recognizes
  letters, talking to the frontend over AppLoad's socket

## Word lists

`wordlists/` has one clue list per difficulty, built from the
[xd crossword corpus](https://xd.saul.pw/data/) by `tools/build_wordlists.py`.
Difficulty is approximated by publication: Easy comes from USA Today and
Universal, Normal from the LA Times, Newsday and CrosSynergy, Hard from the New
York Times and the Wall Street Journal.

## With reNix

[reNix](https://github.com/cyprienruffino/reNix) builds and installs it, from
its `package.nix`. In your config's flake inputs:

```nix
recrossable = { url = "github:cyprienruffino/recrossable"; flake = false; };
```

and in its home-manager configuration:

```nix
remarkable.appload.apps.recrossable.src = inputs.recrossable;
```

## Building

The backend is built with CMake. dlib is downloaded and compiled in, unless
`DLIB_SOURCE_DIR` points to an extracted dlib source tree.

Everything needed is in the [nix-remarkable-sdk](https://github.com/cyprienruffino/nix-remarkable-sdk) dev shell:

```sh
nix develop github:cyprienruffino/nix-remarkable-sdk
```

For the Paper Pro family:

```sh
cmake -B build-rm -G Ninja -DCMAKE_TOOLCHAIN_FILE=$RM_TOOLCHAIN_FILE
cmake --build build-rm
cmake --install build-rm --prefix dist/recrossable
rm-deploy dist/recrossable
```

`rm-deploy` installs it in `/home/root/xovi/exthome/appload/` on the tablet
(tap Reload in AppLoad's menu to load it); `rm-logs recrossable` follows its logs.

## Developing on a PC

The backend can generate a puzzle on its own:

```sh
cmake -B build-pc -G Ninja && cmake --build build-pc
cmake --install build-pc --prefix dist-pc/recrossable
cd dist-pc/recrossable && ./backend/entry --generate easy ginsberg
```

The frontend can be previewed and tested against a mock of AppLoad, which
serves `dev/fixture-puzzle.json`:

```sh
QML_XHR_ALLOW_FILE_READ=1 qml -I dev/mock dev/preview.qml
QML_XHR_ALLOW_FILE_READ=1 qmltestrunner -import dev/mock -input dev/tests
```

## Credits and licences

reCrossable is **[sandsmark](https://github.com/sandsmark)'s
([Martin T. H. Sandsmark](https://github.com/sandsmark)) [reCrossable](https://github.com/sandsmark/recrossable)**,
written for the reMarkable 1. This repository carries it on for current
reMarkable OS; its git history is kept, so `git log` shows who wrote what.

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
