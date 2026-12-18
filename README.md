# smechos-rpm-recipes-upstream-rebuild

Fedora's recipes (spec files, patches, sources lists), imported **unmodified**, for rebuilding. This is the
reference side of [smechos-rpm-recipes](https://github.com/Smech-Labs/smechos-rpm-recipes): nothing in this
repository is changed by SmechOS. It exists so that:

- we can rebuild exactly what Fedora built (the baseline for ABI and behavior comparison),
- every SmechOS change is visible as a plain diff between the two repositories,
- a rebase onto Rawhide is a fast-forward of this repository followed by re-applying our delta.

Status: staging. Nothing here is built by a public pipeline yet.

## Branches

Same release branches as `smechos-rpm-recipes`: `rolling-testing` (newest import) and `rolling` (the import
matching what was promoted).

## Layout

```
<package>/
  <package>.spec     as published by Fedora
  *.patch            as published by Fedora
  sources            as published by Fedora
  FEDORA-COMMIT      src.fedoraproject.org commit this was imported from, branch, and import date
```

Files are never edited here. A fix goes into `smechos-rpm-recipes`, with a patch header explaining it.

## Import

An import robot (planned) tracks Fedora's Rawhide branch, imports changed recipes with their original
history references, and commits them with `FEDORA-COMMIT` set. Imports are committed by the robot only, one
commit per package update, so the history of this repository is the history of Fedora's recipes.

## License and credits

Recipes keep the license they were published with; Fedora's spec files are MIT-licensed. They are the work of
the Fedora Project's package maintainers and the Fedora KDE SIG, and describe software by its upstream authors.
See `CREDITS.md`.
