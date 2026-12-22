# smechos-rpm-recipes-upstream-rebuild

Fedora's recipes (spec files, patches, sources lists), imported **unmodified**, for rebuilding. This is the
reference side of [smechos-rpm-recipes](https://github.com/Smech-Labs/smechos-rpm-recipes): nothing in this
repository is changed by SmechOS. It exists so that:

- we can rebuild exactly what Fedora built (the baseline for ABI and behavior comparison),
- every SmechOS change is visible as a plain diff between the two repositories,
- a rebase onto Rawhide is a fast-forward of this repository followed by re-applying our delta.

Status: staging. The recipes are built in Copr as test builds.

## Branches

Same release branches as `smechos-rpm-recipes`: `rolling-testing` (newest import) and `rolling` (the import
matching what was promoted).

## Layout

```
packages/<package>/
  <package>.spec     as published by Fedora
  *.patch            as published by Fedora
  sources            as published by Fedora
  FEDORA-COMMIT      src.fedoraproject.org commit this was imported from, its branch, date and subject
```

Files are never edited here. A fix goes into `smechos-rpm-recipes`, with a patch header explaining it.

## Import

Recipes are imported by the [SmechOS Import Bot](https://github.com/Smech-Labs/smechos-import-bot). It takes a
package from Fedora's Rawhide dist-git, records the Fedora commit in `FEDORA-COMMIT`, and makes one commit per
package. It replaces a package's directory as a whole, so a hand edit here is lost at the next import.

### Imports made by hand

A recipe can also be imported by hand, in the bot's layout and with the same `FEDORA-COMMIT` fields, so that the
bot takes it over at the next Fedora change. The commit author shows which is which.

| Package | Fedora commit | Why by hand |
|---|---|---|
| `annobin` | `362d663f6784` | It was missing from the original package set, so Fedora's binary, built for an older GCC, ended up in our buildroots. |

## License and credits

Recipes keep the license they were published with; Fedora's spec files are MIT-licensed. They are the work of
the Fedora Project's package maintainers and the Fedora KDE SIG, and describe software by its upstream authors.
See `CREDITS.md`.
