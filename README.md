# CatPackageIndexes

The list of packages the CatEngine **Package Manager** offers. Each package is a Git repository
of its own; this repository only says where they are.

## Adding a package
1. Make your package: a folder with a `package.yaml` (see below), its `Scripts/` and any assets.
   Packages work only through the script core: everything they do is a script.
2. Put it in a public Git repository and tag a release (`v1.0.0`).
3. Open a pull request here adding `packages/<Name>.yaml`:

```yaml
Name: MyPackage              # unique; letters, digits, '.', '-', '_'
DisplayName: My Package
Description: What it does, in a sentence or two.
Author: You
Repository: https://github.com/you/CatPackage-MyPackage
Path: ""                     # the package's folder within the repository ("" = its root)
Keywords: [tools, ui]
Versions:                    # a tag (or branch, or commit) for each release
  - {Version: 1.0.0, Ref: v1.0.0}
```

To release a new version, tag it in your repository and add it to `Versions` with another PR.

## package.yaml
```yaml
Name: MyPackage              # must match the index entry
DisplayName: My Package
Version: 1.0.0
Description: ...
Author: You
License: MIT
ScriptAPI: 2                 # the lowest script core API it needs (CatScriptCore/Core/Version.h)
Dependencies:                # other packages from this index
  OtherPackage: ">=1.2.0"   # >=, >, <=, <, ^ (same major), ==, or *
Link: [somelib]              # system libraries its scripts link to (-lsomelib)
Keywords: [tools]
```

Packages install into `Assets/Packages/<Name>/` in a project, and the project's `Packages.yaml`
records them so a fresh checkout can restore them. A package's own asset files
(`.cat*asset`) keep their handles when installed, so references between its assets hold.

## Review
Pull requests are checked for a working repository and tag, a valid `package.yaml`, and that the
package doesn't reach outside the script core.
