# Developing reCrosswords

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

## Word lists

`wordlists/` has one clue list per difficulty, built from the
[xd crossword corpus](https://xd.saul.pw/data/) by `tools/build_wordlists.py`.
Difficulty is approximated by publication: Easy comes from USA Today and
Universal, Normal from the LA Times, Newsday and CrosSynergy, Hard from the New
York Times and the Wall Street Journal.

