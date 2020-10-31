### Tags and branches

- Each release is identified by a tag of the form `vX.Y.Z` (e.g. `v4.4.0`). All three numbers are included in the tag, although the trailing `.0` is generally omitted in other contexts. Beta releases have a suffix like `b1`.
- Release tags (non-beta) are *annotated*: create the tag with `git tag -a v4.4.0` and paste in the release notes.
- Branches named `branchX.Y` track the latest release in each series. These branches are also used on `readthedocs.org` to host the documentation for that version.
- The branch named `stable` tracks the latest release (same as the most recent `branchX.Y`) and is used as the default version in the docs (so that URLs are stable across versions)

### Release process

1. For a patch release, work on the appropriate `branchX.Y` and cherry-pick as needed. 
1. Release notes live in `docs/releases/vX.Y.Z.rst`, and must be linked from `docs/releases.rst`.
1. Update version numbers in `tornado/__init__.py`. See the comments in `__init__.py` about the `version_info` struct.
1. Tag the release: `git tag -a vX.Y.Z` and paste the release notes into the editor window that pops up.
1. Push the tag to github: `git push origin vX.Y.Z`. Also push all updated branches.
1. When a tag is pushed, source distributions and binary wheels are built on travis-ci and pushed to pypi automatically.
1. If this release creates a new `branchX.Y`, go to `readthedocs.org` and enable builds for that branch.
1. Update the version number on the master branch. In between releases the version number has a `.dev1` suffix (or occasionally `.dev2`, etc, if we want to mark particular milestones in the in-development version): release `4.4.0` is followed by version `4.5.0.dev1`. 
1. Announce on [python-tornado](https://groups.google.com/forum/#!forum/python-tornado) and [python-tornado-announce](https://groups.google.com/forum/#!forum/python-tornado-announce) mailing lists.
