# The registry

A static Bazel registry for patched versions of the shared modules, those
whose versions MODULE.bazel approves, and later for this repository's own
module; nothing else.

It holds gRPC 1.85.0.rowkey.1: gRPC 1.85.0, from the same archive, with one
patch. When a call finds every thread of the synchronous server's thread
limit busy, gRPC 1.85.0 sheds it with RESOURCE_EXHAUSTED, which most
Bigtable clients do not retry; the patch sheds it with UNAVAILABLE, which
every Bigtable client retries. The patch is removed once rowkeydb serves
its data methods through gRPC's callback API, under which a waiting
call holds no thread.

A patched version is named `<upstream version>.rowkey.<n>`, for example
`1.81.1.rowkey.1`, which sorts above the upstream version. A hyphen, as in
`1.81.1-rowkey.1`, would mark a pre-release, which sorts below 1.81.1. No
version number the central registry uses is ever placed here.

`bazelrc/shared.bazelrc` lists the registry at the commit that added its
newest version, before the central registry, which must then be listed
again, and each consumer takes the two lines through its copy of that
file; `scripts/check.sh` refuses `--registry` anywhere else in a
consumer:

```
common --registry=<URL of this directory at a commit>
common --registry=https://bcr.bazel.build
```
