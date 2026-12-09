# studio-updates

Finished, signed releases of a small Blender extension, and nothing else.

The extension fetches a release from here, checks its signature against the keys it already carries, checks
what is inside, and only then installs it. A release that fails any check is never installed, so nothing in
this repository is trusted for being here; it is trusted only for its signature.

- `real/` holds the releases real installs take (it appears with the first release).
- `test/` holds test releases. They are signed with a test-only key under their own namespace and carry the
  test channel, so a real install refuses every one of them.

There is no source code to build here and no issues to file.
