# vir6il's catalog

The apps vir6il publishes. Each one is a release of this repository, and
[vir6il](https://github.com/VIR6IL/vir6il) installs from them: with the Applications app on the
desktop, or `applications/apps` in vir6il's terminal. It is the default source on every vir6il
system.

This repository has no code. Its git history is only this README; the packages are its
[releases](https://github.com/VIR6IL/catalog/releases).

## Using it

In vir6il's terminal:

```
applications/apps        # then, at that focus:
available                # every app here, its newest build, and what is installed
find "notes"             # the apps whose name, title or description holds the word
install [notes]          # with everything it needs
update [notes]           # to its newest build
```

The Applications app lists the same catalog under Available, and installs, updates and uninstalls
from it.

Unauthenticated, GitHub allows 60 API requests an hour per address. Reading the catalog costs one
request per 100 releases, also when nothing in it changed, and downloads do not go through the API.
A source can be given a token to raise the limit, in Applications' sources.

## What a release is

One release per app per build:

| | |
|---|---|
| Tag | `<app-id>@<build>`, e.g. `settings@1.3.0`, `kv-storage@1.0.0` |
| Title | the app's title and build, e.g. `Settings 1.3.0` |
| Notes | a `json5` summary of the app (below), then free text |
| Assets | the package, one asset per directory and per file, each named by its SHA-256 |

Every release is **immutable**: once published, its assets cannot be added, changed or removed,
and its tag cannot move. A published build is never changed. A fix is a new build.

### Assets

A package is stored the way vir6il's content-addressed package store holds it, in the shape of
git's object model:

| Asset | Holds |
|---|---|
| `package.tree` | the package's top directory, in its canonical tree encoding |
| `<sha256>.tree` | every other directory, in the same encoding |
| `<sha256>` | a file, as its plain bytes |
| `<sha256>.zst` | a file where compressing it pays: its bytes as a Zstandard frame, named by the hash of the plain bytes |

A tree lists its entries by name, each with its kind, its hash and, for a file, its size and content
type. The hash of `package.tree` therefore covers every name, byte and content type in the package.
A file that appears twice in a package is one asset.

GitHub computes a SHA-256 digest for every uploaded asset and returns it in its releases API. For
every tree and every plain file here, that digest is the hash in the asset's name; a compressed
file's digest is that of its frame, and the hash in its name is checked when it is unpacked. An install can therefore see every
hash in a package before downloading anything, and downloads only the files the system does not
already have.

### Notes

The notes begin with a summary the catalog is listed from:

````
```json5 vir6il
{"app":"settings","build":"1.3.0","title":"Settings",
 "description":"The system's settings: display, keyboard, appearance, network and more",
 "type":"typescript","ui":{"windows":"one"},"icon":"<sha256 of the icon file>",
 "files":14,"bytes":61234,
 "dependencies":{"webkit":"1.0.0","net-service":"1.2.0"},
 "requires":{},"platform":null}
```
````

- `type`: what the app is, as its `app.json5` says: `typescript`, `javascript`, `python`, `wasm`,
  `confined` or `native`.
- `dependencies`: other apps, each with the lowest build it needs.
- `requires`: for an app that links system libraries, each library with the lowest version.
- `platform`: set for a package that contains native code, e.g. `"fedora-43-x86_64"`, and `null`
  for everything else. A package for another platform is listed, and not offered.

Release notes are the one part of a release that can still be edited, so the summary is only used
for listing. An install checks it against the package's own `app.json5` and refuses a release whose
notes and package disagree.

## What an install checks

Before downloading:

1. The release is immutable.
2. Every asset has a digest, and a tree's or a plain file's matches the hash in its name.

While downloading:

3. Every file's bytes hash to their name.
4. Every tree hashes to its name and is in canonical form.

Before installing anything:

5. The package's `app.json5` matches the tag and the summary.

A failure at any step installs nothing. These checks prove that what is installed is exactly what
was published here. They say nothing about who published it: that rests on who can push to this
repository.

## This catalog and other sources

Anyone can publish apps the same way in a repository of their own, and a vir6il system can add it
as a source in Applications. One rule sets this catalog apart: **native apps are installed
from this repository only.** A native app is a library the runtime loads into its own process, so
where one comes from is not left to a list a person can edit. Apps of every other type run confined,
and are installed from any source.

## Licences

The apps here are vir6il's own, under the Business Source License 1.1 ([LICENSE](LICENSE)), with one
exception: `webkit` is under the GNU Lesser General Public License, and its source is a download beside
each of its releases, `webkit-<version>-source.tar.xz`. The protocol files (`.wit`) are under the Apache
License 2.0. [Licences](https://vir6il.org/manual/licences/) says all of it in plain words.

## Publishing

Maintainers publish from the source repository:

```
scripts/release.sh --catalog            # writes every release under dist/publish/, uploads nothing
scripts/release.sh --catalog --upload   # publishes them here
```

For each app this computes the package's trees and file hashes exactly as an install would,
creates the release as a draft, uploads every asset, publishes it, and then checks every asset's
digest against what was uploaded. A build that is already published with the same contents is left alone; one
that is published with other contents is refused, and needs a higher build. Uploading uses the
GitHub CLI (`gh`), logged in with push access to this repository.

Limits: GitHub allows at most 1000 assets per release and 2 GiB per asset. A bundle that exceeds
either is refused before anything is uploaded.
