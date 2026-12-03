# Contributing to HB_Briefing

This independently maintained project welcomes small, verifiable improvements. No support or review timetable is promised.

- Start with the README and technical documentation. Fork and branch from the default branch.
- Describe the problem, reproduction, expected result and affected platform.
- Use saved or synthetic feed fixtures and deterministic grading tests. Run `PYTHONPATH=src python3 -m unittest discover -s tests -v`; distinguish offline grading, feed retrieval and optional model access. Never commit API keys.
- Include a regression test where practical. Report commands actually run, results and limitations; update documentation alongside behavior changes.
- Do not submit secrets, private records or material without redistribution rights. Preserve existing license and provenance notices.
- Open a focused pull request. Formal releases remain a separate maintainer decision.

For independent maintenance or a fork, begin with the documented build/test path and repository history, subject to applicable licenses.

## Maintainer release checklist

Before pushing a release tag:

- [ ] Set `VERSION` in [src/hbversion.py](src/hbversion.py). Match it to the planned `vX.Y.Z` tag, the [changelog](CHANGELOG.md), and versioned examples in the [README](README.md) and [installation guide](docs/INSTALL.md).
- [ ] Review the platform tables in the README, installation guide, and [release workflow](.github/workflows/release.yml). Check that each installation command refers to an expected artifact and states any architecture or platform limits.
- [ ] From a clean checkout of the intended release commit, install the dependencies and run `PYTHONPATH=src python3 -m unittest discover -s tests -v`. Check that the commit passes CI and smoke-test the documented install and first launch for the platforms you plan to advertise. Use synthetic data and an isolated `HB_BRIEFING_HOME` for upgrade checks when stored data changes.
- [ ] Confirm the tag will point to the reviewed commit. A `v*` tag push triggers the publishing workflow. If running the workflow manually for an existing tag, select that tag as the workflow ref and enter the same tag in the input so the build and release refer to the same commit.

After publication:

- [ ] Compare the actual release assets with the README, installation guide, and release notes. Check the filenames, versions, and architectures, including whether the Windows setup executable was produced. Verify downloads against `SHA256SUMS.txt` and confirm the README Download badge leads to the intended release when it is meant to be the latest.
- [ ] Correct mismatched install instructions or release notes promptly. If the assets came from the wrong commit or a promised build is missing, resolve that before announcing the release.
