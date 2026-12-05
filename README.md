# Drupack deps

This repository has the prebuilt files that a build of [Drupack](https://www.drupal.org/project/drupack) downloads from a host that replaces them in place. A copy here has the same bytes forever, so a pinned SHA-256 stays valid.

The release `sources` has one file for each set of records. Each other release has one file. The Drupack build checks the SHA-256 of a file before it uses it.

| Release | File | Contents | SHA-256 |
|---|---|---|---|
| `sources` | `SHA256.tar` | The sources that `runtime/builder/library-versions.txt` records, with the cache of static-php-cli | the file name |
| `icu-79.1` | `icu-static-windows-x64.zip` | Static libraries of ICU 79.1 for Windows x64 | `add5937b75ab64779c30ba93b61f916122c44a1ccaa798de09c3407a651702e0` |

## ICU for Windows

The zip is a copy of `https://dl.static-php.dev/static-php-cli/deps/icu-static-windows-x64/icu-static-windows-x64.zip`, taken on 2026-12-04. Run 47342691180 of the workflow `build-icu-win.yml` in `static-php/hosted` built it with vcpkg. The license of ICU is in the zip, at `x64-windows-static-v142/share/icu/copyright`.

For a new ICU release:

1. Download the zip from static-php.dev, and read the ICU release in `include/unicode/uvernum.h`.
2. Create a release here, named `icu-VERSION`, with the zip.
3. In Drupack, move the URL in `runtime/builder/spc-icu.patch` and the SHA-256 in `build/windows/build.ps1`.

## Source archives

static-php-cli downloads the newest release of each library. A Drupack build unpacks a source archive first, so it compiles the recorded files and downloads none of them. `runtime/builder/builder-inputs.sh` pins the SHA-256 of one archive, and the archive's name is that SHA-256.

The upstream run of Drupack uploads a new archive when a record moves. Nobody deletes an archive, because each Drupack tag needs its own.
