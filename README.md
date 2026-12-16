# DiSCiNFO for Linux

Command line version of [DiSCiNFO](https://github.com/DiscInfo/DiSCiNFO-for-Windows):
Blu-ray **and** DVD analysis in the style of BDInfo, with the measured
**visible aspect ratio**. It writes the same reports as the Windows app.

## Download

Get `DiSCiNFO-<version>-linux-x64.tar.gz` from the
[Releases](https://github.com/DiscInfo/DiSCiNFO-for-Linux/releases).

Nothing else needs to be installed: `discinfo` is one self-contained file
(.NET included), and a static ffmpeg sits next to it. It runs on 64-bit Linux
with glibc. Tested on Debian 12, Ubuntu 22.04 and 24.04, and Fedora 40.

## Use

```sh
tar xzf DiSCiNFO-1.2.5-linux-x64.tar.gz
./discinfo-linux-x64/discinfo /path/to/disc-or-iso -o report.txt
```

The input can be:
* a Blu-ray folder (with `BDMV`)
* a DVD folder (with `VIDEO_TS`)
* a mounted drive
* an ISO file

| Option | |
| --- | --- |
| `-o, --output <file>` | write the report to a file (default: standard output) |
| `-p, --playlist <name>` | report this playlist / DVD title, e.g. `00800.MPLS` or `"TITLE 01 (VTS_01)"` (can be repeated) |
| `-a, --all` | report every playlist / title |
| `--no-visible-ar` | do not measure the visible aspect ratio |
| `--version` | show the version |

Without `-p` or `-a`, the longest playlist (the main title) is reported. Exit
code 0 means OK, 1 an error, 2 bad arguments.

The report contains an extra line such as:

```
Aspect Ratio:           2.40:1 (1920x800)
```

It gives the aspect ratio of the picture that is actually visible, without
the black bars. It works for anamorphic DVDs too. The `Video:` line keeps the
coded value (16:9 or 4:3), as in BDInfo.

The `Subtitle:` lines of the quick summary also show the caption count, including
forced captions. Audio and subtitle streams without a language are listed as
`Undetermined`:

```
Subtitle:       English / 23.03 kbps / 1066 Captions
```

Copy-protected discs must be decrypted first, as with BDInfo.

## Source

The source lives in
[DiSCiNFO-for-Windows](https://github.com/DiscInfo/DiSCiNFO-for-Windows): the
disc and report code is shared, and the Linux command line is in `cli/`.
Bugs and ideas: please open an issue there.

## License

LGPL 2.1, like BDInfo (see LICENSE). Bundled components are listed in
`THIRD-PARTY-NOTICES.txt` inside the download. The source of the bundled
ffmpeg is attached to every release.
