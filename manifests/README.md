# Manifests

`scripts/manifest.sh` writes the manifest of an image. A manifest lists:

- the image's configuration: its command, entry point, environment,
  shell, user and working directory;
- the version of every Debian package;
- the type, mode, owner and extended attributes of every file;
- the SHA-256 of every regular file;
- the versions of the tools installed outside Debian's packages.

A manifest is 29 to 38 MB, so the manifests are kept as assets of this
repository's releases and compressed with zstd, as `manifest-*.txt.zst`.
`SHA256SUMS` here holds the checksums of the decompressed files. Each
manifest is named by the first eight hexadecimal digits of the digest of
the linux/amd64 image it describes.

- `manifest-cc9f664b.txt` describes the image `image.bzl` names,
  `sha256:cc9f664b3e6036b303b0e8385b79440da901d429b9c7bad7eacd4aec3a96a462`,
  which `scripts/build-image.sh` builds from `recipe/Dockerfile` as the
  release `v0.15.0` holds it.
- `manifest-471ffa4c.txt` describes the image of `v0.12.0` to `v0.14.0`,
  `sha256:471ffa4c2585a4ac4d9eb6d14841bed4fe129fa3899f3d3b9763ce1a6a54a178`,
  which `scripts/build-image.sh` builds from `recipe/Dockerfile` at
  93dbe44.
- `manifest-a544f120.txt` describes the image of `v0.11.0`,
  `sha256:a544f120db73d9634592e4b9e02e8c853333dbd22f59d376f31af515eecb8758`,
  which `scripts/build-image.sh` builds from `recipe/Dockerfile` at
  b1432a3.
- `manifest-c811e741.txt` describes the image of `v0.5.0` to `v0.10.0`,
  `sha256:c811e74114ebedf787178468c9a796e4e37ae7e55f2d2fdc63501ea940c04515`,
  which `scripts/build-image.sh` builds from `recipe/Dockerfile` at
  e68c7b2.
- `manifest-c5d4150a.txt` describes the image of `v0.4.0` and `v0.4.1`,
  `sha256:c5d4150af77c2091b3c30f52f9d5eb2c97d18ab6fde286e60785821c7e67bf60`,
  which `scripts/build-image.sh` builds from `recipe/Dockerfile` at
  7af55f6.
- `manifest-8acf5b2f.txt` describes the image of `v0.3.1` and `v0.3.2`,
  `sha256:8acf5b2febb45185469a30b5e47d1601a611f21e637e17f2e109abe86a69ab97`,
  which `scripts/build-image.sh` builds from `recipe/Dockerfile` at
  df0359a.
- `manifest-a612ddba.txt` describes the image of `v0.3.0`, superseded,
  `sha256:a612ddbaafe981453ff6ea9a2fee8906462be071b4f6369279d28b7f64fdfc15`,
  which `scripts/build-image.sh` builds from `recipe/Dockerfile` at
  d815082; it differs from `8acf5b2f` in holding Go 1.27.1, with which
  golangci-lint 1.64.8 does not type-check rowkeydb's Go code.
- `manifest-07ce31e8.txt` describes the image of `v0.2.0`,
  `sha256:07ce31e8be9d63aadccae2a36dfcbb30c2250ef8e7279366e661536f0b14cd3e`,
  which `scripts/build-image.sh` builds from `recipe/Dockerfile` at 0e4332f.
- `manifest-a1c8fa1e.txt` describes the image the releases `v0.1.0` and
  `v0.1.1` name,
  `sha256:a1c8fa1e1a3b49e61cfcd3240e18d4a1288b6375fb95e025c3d31f7f37b0145e`,
  built from `recipe/Dockerfile.ci`. It is the linux/amd64 image of index
  `sha256:9716b9a8...` in `ghcr.io/chanzo-dev/rowkeydb-ci`.
- `manifest-4f804cd9.txt` describes the other build of
  `recipe/Dockerfile.ci` on 2026-10-01,
  `sha256:4f804cd9db4a8924bfcd27dc4b6b98011e514657041758ecf67f2ed580cf09a1`.
  It is the linux/amd64 image of index `sha256:fc492a87...`, which
  rowkeydb's self-hosted runners held.

The images `a1c8fa1e` and `4f804cd9` have the same configuration,
packages, extended attributes and tool versions. They differ in five paths
and in nothing else:

- the Bazel server's log written while the image was built (its name, its
  content and the link to it);
- tflint's record of a version check
  (`/root/.cache/tflint/version_check_cache.json`);
- terraform's checkpoint signature (`/root/.terraform.d/checkpoint_signature`);
- wget's HSTS list (`/root/.wget-hsts`).

No build or check reads these files: Bazel runs with `HOME=/tmp`, and
terraform with `HOME=/workspace`. The two images are therefore equivalent
for every build. The releases `v0.1.0` and `v0.1.1` name the first, which
a new pull of the index obtains.

The manifest of the image `07ce31e8` lists the configuration, packages and
extended attributes of `a1c8fa1e`. It differs from `a1c8fa1e`'s manifest
in the following, which RowKeyDB's `design/shared_build_architecture.md`
lists as the rebuild's intended changes, and in nothing else:

- Bazelisk holds Bazel 7.6.1, the version the consumers use, where
  `a1c8fa1e` holds 9.2.0, the highest version Bazel had released when
  that image was built, which Bazelisk took for the latest. The other
  tools have the same versions.
- Absent or changed, because their content or name depends on the time
  or the machine of the build:
  - tflint's record, terraform's checkpoint signature and wget's HSTS
    list, named above, and terraform's record of its latest release
    (`/root/.terraform.d/checkpoint_cache`);
  - Bazel 9.2.0's install base and output base, with its server's log
    (`/root/.cache/bazel/_bazel_root`);
  - gcloud's records of its update check and survey prompt, its logs, and
    its answer to whether it runs on Compute Engine (in
    `/root/.config/gcloud`, which keeps gcloud's configuration);
  - Go's build cache and telemetry counters (`/root/.cache/go-build`,
    `/root/.config/go/telemetry`) and its checksum database's records
    (`/root/go/pkg/sumdb` and `/root/go/pkg/mod/cache/download/sumdb`);
  - pip's HTTP cache (`/root/.cache/pip/http-v2`);
  - the Python bytecode of the environment `/opt/ansible-env`, which
    records the times of its sources; the `RECORD` files of the packages
    pip installs there no longer list it, while pip's own, written when
    the environment is made, still does;
  - the logs of apt, dpkg and update-alternatives under `/var/log`, and
    the caches of ldconfig (`/var/cache/ldconfig/aux-cache`) and
    fontconfig (the `.cache-9` files in `/var/cache/fontconfig`);
  - the machine identifiers: `/var/lib/dbus/machine-id` is absent and
    `/etc/machine-id` is empty;
  - the build machine's resolver configuration
    (`/run/systemd/resolve/stub-resolv.conf`).
- Absent, because it varies from one build to the next: gcloud's Python
  bytecode (under `/usr/local/google-cloud-sdk`), which gcloud compiles
  with several worker processes and which depends on how the files are
  shared among them.
- Absent with them, the directories which held nothing else:
  `/root/.cache/bazel` and `/root/.cache/pip`.

The files under `/opt/maven_cache` keep their contents and modes; only
their times, which a manifest does not list, are 1970-01-01.

The manifest of the image `8acf5b2f` differs from that of `07ce31e8` in
the following, which RowKeyDB's `design/shared_build_architecture.md`
lists as the later changes made in the image, and in nothing else: the
configuration, the Debian packages, the extended attributes and the tool
versions are the same.

- The MSan builds of libc++, libc++abi, libc++experimental and libunwind
  (`/usr/lib/llvm-19/lib/msan/*.a`) are built from the LLVM 19.1.7
  sources, the release of the clang 19 and libc++ headers in the image,
  where `07ce31e8`'s were built from 19.1.0.
- `/usr/bin/gcov` and `/usr/bin/cpp` link to `gcov-14` and `cpp-14`,
  where they linked to GCC 13's, so that coverage reads GCC 14's objects
  with GCC 14's `gcov`.

The manifest of `a612ddba`, the superseded image of `v0.3.0`, differs
from `8acf5b2f`'s in Go alone: 1.27.1 under `/usr/local/go`, and
golangci-lint 1.64.8 built by it.

The manifest of the image `c5d4150a` differs from that of `8acf5b2f` in
Go and golangci-lint, the move RowKeyDB's design lists after the later
changes, and in nothing else: Go 1.27.3 under `/usr/local/go`, where
`8acf5b2f` holds 1.25.14; golangci-lint 2.15.0 built by it, at
`/usr/local/bin/golangci-lint`, where `8acf5b2f` holds 1.64.8, with the
sources of its modules under `/root/go/pkg/mod`, which Go's checksum
database fixes; the empty directory its build leaves,
`/root/.cache/goimports` in place of `/root/.cache/go/imports`; and the
two versions the tools section reports. The configuration, the Debian
packages and the extended attributes are the same.

The manifest of the image `c811e741` differs from that of `c5d4150a` in
Bazel alone: Bazelisk holds Bazel 8.8.0, under the SHA-256 Bazel
publishes for `bazel-8.8.0-linux-x86_64`, where `c5d4150a` holds 7.6.1,
with the record Bazelisk keeps of the download; `/workspace/.bazelversion`
names 8.8.0; and the tools section reports the version Bazelisk holds.
The configuration, the Debian packages, the extended attributes and every
other file are the same. It was built once, on the owner's machine, by
the owner's decision of 2026-10-28, where earlier images were built twice
on different machines.

The manifest of the image `a544f120` differs from that of `c811e741` in
lld alone: the Debian package `lld-19`, at the version of `clang-19`
and `libllvm19`, from the same apt.llvm.org build, with its files under
`/usr/lib/llvm-19/bin`, its links in `/usr/bin`, its documentation and
dpkg's records of it; the link `/usr/bin/ld.lld` to `ld.lld-19`, which
the recipe makes; and dpkg's `status` and `status-old`, which list the
new package. The configuration, the extended attributes, the tool
versions and every other file are the same. It was built once, on a
GitHub-hosted runner, by the owner's decision of 2026-11-15.

The manifest of the image `471ffa4c` differs from that of `a544f120` in
the following, and in nothing else: the configuration, the extended
attributes and the tool versions are the same. It was built on
GitHub-hosted runners, by the owner's decisions of 2026-11-28, from
1fbeba1 and from the two commits that corrected the recipe, 3037378 and
93dbe44. The manifests of the last two builds are equal; the first
differs from them in the empty directory `/root/.cache/tflint` alone.

- The Debian packages: without maven and default-jdk and the 194
  packages installed for them alone, among them OpenJDK 21, the
  desktop, X11, Mesa and sound libraries the full JDK needs, and
  systemd, systemd-resolved, systemd-timesyncd and dbus; with
  binfmt-support and libpipeline1, which apt installs because
  `llvm-19-runtime` and `llvm-21-runtime` recommend
  `binfmt-support | systemd`.
- Without the removed packages' files and the files their installation
  generated: the MIME database; the bytecode of `python3-dbus` and
  `python3-gi`; their alternatives and the links of them; systemd's and
  dbus's unit links, records and rc links and the directories
  `systemd-tmpfiles` makes; the files the JVM writes, the Java trust
  store among them; fontconfig's cache and log; the caches of GTK, GLib
  and gdk-pixbuf; and dpkg's trigger interests and stat overrides for
  them. Without `/opt/maven_cache`.
- With the files of binfmt-support and libpipeline1, their unit and rc
  links, and the records `update-binfmts` writes for `llvm-19-runtime`,
  `llvm-21-runtime` and `python3.12`.
- Without systemd's and dbus's four accounts and five groups in
  `/etc/passwd`, `/etc/group`, `/etc/shadow` and `/etc/gshadow`, whose
  backups are the base image's own; the group `_ssh` has the id 101,
  where it had 102. Without systemd's entries in `/etc/nsswitch.conf`,
  `/etc/pam.d/common-session`, pam's records and debconf's list of PAM
  profiles.
- `/etc/default/locale` is a file with the same content, where systemd
  had made it a link to `/etc/locale.conf`. The links that enable
  gnupg's user sockets name `/lib/systemd/user` in place of
  `/usr/lib/systemd/user`: without systemctl, deb-systemd-helper makes
  them itself. Each names the same file.
- Without `/root/.cache/tflint`, which the recipe no longer lets tflint
  make.
- The records of these changes: dpkg's `status`, `status-old` and
  trigger file, apt's `extended_states`, the linker's cache, and
  debconf's backups of its database.

The manifest of the image `cc9f664b` differs from that of `471ffa4c` in
the following, and in nothing else: the configuration, the extended
attributes and the tool versions are the same. It was built twice on
2026-12-12, on two GitHub-hosted runners, by the owner's decision of
2026-12-11, and the two builds gave the same digest.

- The Debian packages: without the 20 packages of LLVM 19 (clang 19 and
  its tools, lld 19, LLVM 19 with its libraries and tools, and libc++,
  libc++abi and libunwind 19); with the six of LLVM 21 that clang 21
  adds, `libc++-21-dev`, `libc++1`, `libc++abi-21-dev`, `libc++abi1`,
  `libclang-21-dev` and `lld-21`, from the apt.llvm.org build of the
  fourteen packages of LLVM 21 the image already held. No other package
  changed.
- Without the removed packages' files and with the added ones', and dpkg's
  records of each. LLVM 21's libc++ packages hold their libraries in
  `/usr/lib/x86_64-linux-gnu`, where LLVM 19's held links into
  `/usr/lib/llvm-19/lib`, and `/usr/include/c++/v1` links to LLVM 21's
  headers.
- The builds of libc++ and libc++abi for each sanitizer, from the LLVM
  21.1.8 sources. For MSan, with libc++experimental and libunwind, static
  libraries under `/usr/lib/llvm-21/lib/msan`, in place of those under
  `/usr/lib/llvm-19/lib/msan`. For TSan, under `/usr/lib/llvm-21/lib/tsan`,
  and for ASan with UBSan, under `/usr/lib/llvm-21/lib/asan`, shared
  libraries: in each directory `libc++.so`, `libc++.so.1`,
  `libc++.so.1.0`, `libc++abi.so`, `libc++abi.so.1` and
  `libc++abi.so.1.0`, each library recording `$ORIGIN` as its only
  run-time path. Under `/usr/local/include/c++/v1-asan`, a copy of LLVM
  21's headers with the `__config_site` of the build for ASan with UBSan,
  which differs from LLVM 21's in `_LIBCPP_INSTRUMENTED_WITH_ASAN` alone.
- `/usr/bin/clang`, `/usr/bin/clang++` and `/usr/bin/ld.lld` link to the
  names of version 21. Without `/etc/apt/sources.list.d/llvm-19.list` and
  the record `update-binfmts` wrote for `llvm-19-runtime`.
- Without golangci-lint's list of versions in Go's module cache, the file
  `list` in `/root/go/pkg/mod/cache/download/github.com/golangci/`
  `golangci-lint/v2/@v`, which named v2.15.0 alone. To look up whether the
  version asked for is retracted and whether golangci-lint is deprecated,
  `go install` fetches the go.mod and metadata of its latest version, and
  writes the list from the versions whose go.mod it holds. Since
  golangci-lint v2.16.0 was published on 2026-12-09, a build made since
  then by the earlier recipe holds v2.16.0's go.mod and metadata as well;
  the recipe now removes them, with the list, so that the image does not
  depend on the day of its build.
- The records of these changes: dpkg's `status` and `status-old`, apt's
  `extended_states` and the linker's cache.
