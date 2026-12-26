[![Readme Card](https://github-readme-stats-fast.vercel.app/api/pin/?username=cyclone-github&repo=passgen&theme=gruvbox)](https://github.com/cyclone-github/passgen/)

[![GitHub issues](https://img.shields.io/github/issues/cyclone-github/passgen.svg)](https://github.com/cyclone-github/passgen/issues)
[![License](https://img.shields.io/github/license/cyclone-github/passgen.svg)](LICENSE)
[![GitHub release](https://img.shields.io/github/release/cyclone-github/passgen.svg)](https://github.com/cyclone-github/passgen/releases)
[![Go Reference](https://pkg.go.dev/badge/github.com/cyclone-github/passgen.svg)](https://pkg.go.dev/github.com/cyclone-github/passgen)
[![CI](https://github.com/cyclone-github/passgen/actions/workflows/deps-ci.yml/badge.svg?branch=main)](https://github.com/cyclone-github/passgen/actions/workflows/deps-ci.yml)

# passgen - Cyclone's Password Generator

![image](https://i.imgur.com/9XzZVIm.png)

A lightweight password generator written in pure Go which creates random passwords using uppercase letters, lowercase letters, digits and special characters.

Password lengths range from 8 to 1,000 characters. PassGen can generate anywhere from 1 to 100,000 passwords using its interactive CLI interface.

## Installation

PassGen can be downloaded as a ready-to-use executable or compiled from source code using Go.

### Option 1: Download the latest release (recommended for most users)

Download: https://github.com/cyclone-github/passgen/releases/latest

### Option 2: Install the latest stable release using Go

If you have Go installed, the following command will automatically download, compile and install the latest stable release of passgen.

```bash
go install -trimpath -ldflags="-s -w" github.com/cyclone-github/passgen@latest
```

### Option 3: Install the latest development version using Go

If you want the newest features and improvements before they are officially released, use the following command to download, compile and install passgen directly from the repository's main branch.

```bash
go install -trimpath -ldflags="-s -w" github.com/cyclone-github/passgen@main
```

### Features:

- Random password generation
- Uppercase and lowercase letters
- Digits and special characters
- Configurable password length from 8 to 1,000 characters
- Generate 1 to 100,000 passwords per session
- Interactive CLI interface
- Password length and count validation
- Linux, Windows and macOS support
- Pure Go implementation
- No third-party Go module dependencies

### Example Usage:

```
$ ./passgen.bin
 -----------------
| Cyclone PassGen |
 -----------------

Password length: 20
Number of passwords to generate: 10
,r/a/B6l.h0Ya#$\?dT.
c78i7/98"98*Y\G!]05<
fYex2u.a7\97dZ21829-
R"u51I8+]SP%]95*9o^^
9Y2'|47T=B1b.4\0hz53
f+Z89]J4v$l5}e2W<81I
<f2,1s0n3"o5V?(>?}]c
5z:7r1GSi(#f2[I=2g05
.O;&&at<1MC^76N.{{'4
*u15$4,A-5R9K]3OjX8p
```

### Supported Characters:

| Character Type | Supported Characters |
|---|---|
| Lowercase | abcdefghijklmnopqrstuvwxyz |
| Uppercase | ABCDEFGHIJKLMNOPQRSTUVWXYZ |
| Digits | 0123456789 |

Supported special characters:

```
!@#$%^&*()_+-=[]{}\|;':"<>,.?/
```

### Supported Options:

| Input | Minimum | Maximum |
|---|---:|---:|
| Password length | 8 | 1,000 |
| Number of passwords | 1 | 100,000 |

### Compile from source:

If you want the latest features, compiling from source is the best option since the release version may run several revisions behind the source code.

Requirements:

- Git
- Go (see [go.mod](go.mod) for the minimum required Go version)

Clone the repository:

```bash
git clone https://github.com/cyclone-github/passgen.git
cd passgen
```

Compile the binary:

```bash
go build -trimpath -ldflags="-s -w" .
```

To compile and install the binary to your Go binary directory:

```bash
go install -trimpath -ldflags="-s -w" .
```

Compile from source code how-to:

- https://github.com/cyclone-github/scripts/blob/main/intro_to_go.txt

### Changelog:

| Version | Date | Changes |
|---|---|---|
| v0.1.2 | 2023-02-09 | Use crypto/rand to create password seed |
| v0.1.1 | 2023-01-11 | Added sanity checks to password length and count inputs |
| v0.1.0 | 2023-01-10 | Initial release |

### License:

- GNU General Public License v2.0.
- Do not plagiarize, remove copyright notices, claim my work as your own, or redistribute any content in violation of the GPL v2.0 License.
- See [LICENSE](LICENSE) for licensing information.

If you found PassGen to be helpful, please consider giving this repository a star!
