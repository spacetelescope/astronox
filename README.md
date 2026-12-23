<a href="https://stsci.edu">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/spacetelescope/branding/blob/81b7021231e885bda9c022e6c082b3cf26009b3b/stsci_pri_combo_mark_horizonal_dark_bkgd.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://github.com/spacetelescope/branding/blob/81b7021231e885bda9c022e6c082b3cf26009b3b/stsci_pri_combo_mark_horizonal_light_bkgd.svg">
    <img src="https://github.com/spacetelescope/branding/blob/81b7021231e885bda9c022e6c082b3cf26009b3b/stsci_pri_combo_mark_horizonal_white_bkgd.svg" alt="Space Telescope Science Institute" width="83%" style="margin-left: auto;"/>
  </picture>
</a>

# astronox

[![build](https://github.com/spacetelescope/astronox/actions/workflows/build.yml/badge.svg)](https://github.com/spacetelescope/astronox/actions/workflows/build.yml)
[![tests](https://github.com/spacetelescope/astronox/actions/workflows/tests.yml/badge.svg)](https://github.com/spacetelescope/astronox/actions/workflows/tests.yml)
[![Powered by STScI](https://img.shields.io/badge/powered%20by-STScI-blue.svg?colorA=707170&colorB=3e8ddd&style=flat)](https://www.stsci.edu)
[![ReadTheDocs](https://readthedocs.org/projects/astronox/badge/?version=latest)](https://astronox.readthedocs.io/en/latest/?badge=latest)

Opinionated nox configuration for astronomy packages

## Reporting Bugs / Requesting a New Feature

If you encounter a bug or would like a new feature, open an issue:
https://github.com/spacetelescope/astronox/issues

## Suggesting Code Changes / Contributions

This package is open source at https://github.com/spacetelescope/astronox.
New contributions and contributors are very welcome!
All contributors should abide by the [Space Telescope Code of Conduct](./CODE_OF_CONDUCT.md).

> [!TIP]
> If you are new to GitHub, `git`, or version-control systems in general,
> refer to the [GitHub tutorial](https://docs.github.com/en/get-started/git-basics/set-up-git)
> and / or the [`git` reference manual](https://git-scm.com/docs),
> or reach out to a package maintainer for help.

To suggest a specific code change, or to contribute new code:

1. Fork this repository: https://github.com/spacetelescope/astronox/fork
2. Clone your fork to your local machine.
3. Install `pre-commit` with `pip install pre-commit`, and then set up commit hooks with `pre-commit install`
4. Install the package with `pip install -e .`, ideally to a fresh virtualenv or Conda environment.
5. Switch to a new branch (`git switch -b my_cool_feature`) and use your editor of choice to make changes to the codebase.
6. Commit your changes (`git commit`) and push your branch to the remote (`git push`).
7. Open a new pull request: https://github.com/spacetelescope/astronox/pulls
8. Complete any required items in the pull request description.

> [!NOTE]
> Code style generally conforms to [PEP8](https://peps.python.org/pep-0008/),
> enforced using [`ruff`](https://docs.astral.sh/ruff/).
> `ruff` will automatically pick up the appropriate configuration and perform only the checks that are turned on for our repository.

> [!NOTE]
> Docstrings conform to the [Numpy style guide](https://numpydoc.readthedocs.io/en/latest/format.html), enforced with [`numpydoc-validation`](https://numpydoc.readthedocs.io/en/latest/validation.html).
