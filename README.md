# DiSCiNFO for Linux

Command line version of [DiSCiNFO](https://github.com/DiscInfo/DiSCiNFO-for-Windows):
Blu-ray **and** DVD analysis in the style of BDInfo, with the measured
**visible aspect ratio**. It writes the same reports as the Windows app.

## Public test version

[1.2.7-beta.1](https://github.com/DiscInfo/DiSCiNFO-for-Linux/releases/tag/v1.2.7-beta.1)
integrates the DVD paired-edge detector and per-picture decoder quality checks.
Extract it into a separate folder to compare with stable 1.2.6. Keep the included
`ffmpeg` directory, which now also contains `frame_decode`.
[Validation and limitations](https://github.com/DiscInfo/DiSCiNFO-for-Windows/blob/v1.2.7-beta.1/docs/1.2.7-beta.1.md).

## Download

Get `DiSCiNFO-<version>-linux-x64.tar.gz` from the
[Releases](https://github.com/DiscInfo/DiSCiNFO-for-Linux/releases).

Nothing else needs to be installed: `discinfo` is one self-contained file
(.NET 10 included), and a static ffmpeg sits next to it. It runs on 64-bit Linux
with glibc. Version 1.2.6 was tested on Debian 12 and Ubuntu 22.04/24.04.
The 1.2.7-beta.1 package also passed a synthetic UDF DVD report check on those
three distributions. Fedora 40 was tested with 1.2.5 but has not been rechecked.

## Use

```sh
tar xzf DiSCiNFO-1.2.6-linux-x64.tar.gz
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
code 0 means OK, 1 an error (including a failed title or stream scan), 2 bad
arguments. Reports containing scan warnings are still written, but return code 1.
Incomplete DVD copies with missing VOB sequence entries, partial sectors or title
references beyond the available VOB data are rejected. Copy the complete VIDEO_TS
folder again when this occurs. These checks are not a full video-stream validator.

Direct image access requires UDF. For an ISO9660-only DVD image, mount or extract
it and open the VIDEO_TS folder.

The report contains an extra line such as:

```
Aspect Ratio:           2.40:1 (1920x800)
```

It gives the aspect ratio of the picture that is actually visible, without
the black bars. It works for anamorphic DVDs too. The `Video:` line keeps the
coded value (16:9 or 4:3), as in BDInfo. A bounded second sampling pass checks weak
agreement and possible format changes. The 704/720-column calculation is unchanged
from 1.2.5. In 1.2.7-beta.1, DVDs use paired clear-edge votes over the full
bounded sampling grid. Corrupt pictures are excluded and suspect field pictures
request full decoding of the same region. Blu-ray keeps the existing detector.

The `Subtitle:` lines of the quick summary also show the caption count, including
forced captions. Audio and subtitle streams without a language are listed as
`Undetermined`:

```
Subtitle:       English / 23.03 kbps / 1066 Captions
```

DVD subtitle bitrates use three decimals; Blu-rays keep two. Successfully scanned
empty subtitle tracks show `0 Captions`. DVD quick summaries include `Standard:`
with PAL or NTSC. Reports have separate `BDInfo: 0.7.6.2` and `DiSCiNFO: 1.2.6`
version lines. Audio bitrate padding and forced-caption spacing are reduced.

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
