# Pandora

A 10×10 international draughts engine compatible with the [Hub protocol](https://github.com/rhalbersma/scan/blob/master/protocol.txt).

## Usage

Download an archive from [Releases](https://github.com/timvermeulen/pandora/releases), extract it, and point your Hub GUI to `pandora` (keep the `data/` folder alongside it). 5-piece endgame tablebases are included.

On x86-64, use `pandora` by default or `pandora-avx512` on CPUs with AVX-512 VNNI.

On macOS, clear the quarantine flag once after extracting:

```sh
xattr -dr com.apple.quarantine /path/to/pandora-folder
```

## 6-piece tablebase

An optional 6-piece tablebase (`bb6.packed.bin`) is available on the [Releases](https://github.com/timvermeulen/pandora/releases) page. Drop it into `data/` and restart. Scan 3.1 bitbase directories also work via `bb-path`.

## License

See [LICENSE.txt](LICENSE.txt).
