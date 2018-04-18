## Pushing a new release
- Increment version number in `version.py`
- Generate changelog with `github_changelog_generator Zulko/moviepy --bug-labels bug-fix --future-release vX.X.X`
- Run `python setup.py sdist upload`
- ...