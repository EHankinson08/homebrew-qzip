# homebrew-qzip

Homebrew tap for [QZip](https://github.com/EHankinson08/QZip)'s standalone engine, `qze` (macOS and Linux, Intel and ARM).

```sh
brew install EHankinson08/qzip/qzip
qze c -2 data.csv data.csv.qze    # compress (Quick)
qze d data.csv.qze data.csv       # decompress
```

The formula installs the prebuilt release binaries and checks them against the release SHA-256 checksums.
The source of truth for this formula is `packaging/homebrew/qzip.rb` in the main repository; see
[docs/USE-WHEN.md](https://github.com/EHankinson08/QZip/blob/main/docs/USE-WHEN.md) for when QZip is the right choice.

License: GPL-3.0-or-later, same as QZip.
