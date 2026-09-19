# VIR6IL Catalog

The apps VIR6IL publishes. Each one is a release of this repository, and the system's package
manager (the Applications app, or `v6l` on the command line) installs from them. It is the default
source on every VIR6IL system.

This repository has no code. Its git history is only this README; the packages are its
[releases](https://github.com/VIR6IL/catalog/releases).

> **Status:** no apps are published yet. The tools that publish to this catalog and install from
> it are still being built.

## What a release is

One release per app per build:

| | |
|---|---|
| Tag | `<app-id>@<build>`, e.g. `settings@1.0.0`, `kv-storage@1.0.2` |
| Title | the app's title and build, e.g. `Settings 1.0.0` |
| Notes | a `json5` summary of the app (below), then free text |
| Assets | the package, one asset per directory and per file, each named by its SHA-256 |

Every release is **immutable**: once published, its assets cannot be added, changed or removed,
and its tag cannot move. A published build is never changed. A fix is a new build.

### Assets

A package is stored the way VIR6IL's content-addressed package store holds it, in the shape of
git's object model:

| Asset | Holds |
|---|---|
| `package.tree` | the package's top directory, in its canonical tree encoding |
| `<sha256>.tree` | every other directory, in the same encoding |
| `<sha256>` | every file, as its plain bytes |

A tree lists its entries by name, each with its kind, its hash and, for a file, its size and content
type. The hash of `package.tree` therefore covers every name, byte and content type in the package.
A file that appears twice in a package is one asset.

GitHub computes a SHA-256 digest for every uploaded asset and returns it in its releases API. For
every asset here, that digest is the hash in the asset's name. An installer can therefore see every
hash in a package before downloading anything, and downloads only the files the system does not
already have.

### Notes

The notes begin with a summary the catalog is listed from:

````
```json5 vir6il
{ app: "settings", build: "1.0.0", title: "Settings",
  description: "The system's settings: display, keyboard, appearance, network and more",
  type: "web", icon: "<sha256 of the icon file>", files: 14, bytes: 61234,
  dependencies: { "webkit": "1.0.0", "net-service": "1.2.0" },
  requires: {}, platform: null }
```
````

- `dependencies`: other apps from this catalog, each with the lowest build it needs.
- `requires`: for a native app, the system libraries it links, each with the lowest version.
- `platform`: set for a package that contains native code, e.g. `"fedora-43-x86_64"`, and `null`
  for everything else.

Release notes are the one part of a release that can still be edited, so the summary is only used
for listing. An install checks it against the package's own `app.json5` and refuses a release whose
notes and package disagree.

## What an install checks

Before downloading:

1. The release is immutable.
2. Every asset has a digest, and it matches the hash in its name.

While downloading:

3. Every file's bytes hash to their name.
4. Every tree hashes to its name and is in canonical form.

Before installing anything:

5. The package's `app.json5` matches the tag and the summary.

A failure at any step installs nothing. These checks prove that what is installed is exactly what
was published here. They say nothing about who published it: that rests on who can push to this
repository.

## Using it

This repository is the default source, named `vir6il`, on every VIR6IL system. Adding it by hand:

```
v6l sources add vir6il VIR6IL/catalog
v6l available
v6l install settings
```

The Applications app lists the same catalog under Available, and installs, updates and uninstalls
from it.

Unauthenticated, GitHub allows 60 API requests an hour per address. Refreshing the catalog costs
one request per 100 releases, and downloads do not go through the API. A source can be given a
token to raise the limit.

## Publishing

Maintainers publish a packed app bundle with:

```
v6ldev publish <app>.app --upload --repo VIR6IL/catalog
```

It computes the package's trees and file hashes exactly as an install would, creates the release as a
draft, uploads every asset, publishes it, and then checks every asset's digest against its name.
Uploading uses the GitHub CLI (`gh`), logged in with push access to this repository.

Limits: GitHub allows at most 1000 assets per release and 2 GiB per asset. `v6ldev publish` refuses
a bundle that exceeds either.
