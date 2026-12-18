# redhat-systemd-presets

The redhat-systemd-presets package

## Versioning Policy

### Fedora

#### Rawhide
Changes made in Rawhide always bump the `Version:` field in the spec file.
In Rawhide, the `Release:` field should only be incremented in the event that
a non-functional change is submitted (such as bumping the release to rebuild).

Example:
`redhat-system-release-100-1.fc45` -> `redhat-system-release-101-1.fc45`

#### Stable (and post-Branch) Releases
When Rawhide is branched for release stabilization, the branched version will
retain the `Version:` for its entire lifetime. Changes added to the stable
Fedora branch will always increment the `Release:` field.

Example:
`redhat-system-release-100-1.fc44` -> `redhat-system-release-100-2.fc44`

