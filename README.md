# reCrosswords

A crossword game for the reMarkable Paper Pro and Paper Pro Move: write
the letters in the squares with the pen.

<img src="docs/screenshot.png" width="320" alt="reCrosswords on a reMarkable Paper Pro Move, with POX written in 2 Across">

## Features

- **A new puzzle every time**, generated on the tablet.
- **Three difficulties**, with clues from real newspaper crosswords.
- **Write with the pen**: letters are read as you write them; the eraser
  clears a square.

## Install

You need a tablet in developer mode, with
[xovi](https://github.com/asivery/xovi) and
[AppLoad](https://github.com/asivery/rm-appload). The easiest way to get
them is [Vellum](https://github.com/vellum-dev/vellum-cli):
`vellum add appload`.

Then, from a PC, with the tablet connected over USB (or use its Wi-Fi
address instead of `10.11.99.1`):

```sh
curl -L https://github.com/cyprienruffino/reCrosswords/releases/latest/download/recrosswords-aarch64.tar.gz | ssh root@10.11.99.1 'tar -xzf - -C /home/root/xovi/exthome/appload/'
```

and tap **Reload** in AppLoad's menu. SSH asks for the tablet's password,
shown in Settings, on the *Copyrights and licenses* page.

- **Update**: run the same command, with reCrosswords closed.
- **Uninstall**: `ssh root@10.11.99.1 rm -r /home/root/xovi/exthome/appload/recrosswords`.

### With reNix

If you use [reNix](https://github.com/cyprienruffino/reNix), add the repo
to your configuration's flake inputs:

```nix
recrosswords = { url = "github:cyprienruffino/reCrosswords"; flake = false; };
```

and the app to its home-manager configuration:

```nix
remarkable.appload.apps.recrosswords.src = inputs.recrosswords;
```

## Building

See [docs/development.md](docs/development.md).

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
