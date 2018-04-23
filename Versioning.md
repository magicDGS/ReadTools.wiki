# User versioning

Our versioning system for the user follows [Semantic Versioning (SemVer)](http://semver.org/)
(_MAJOR.MINOR.PATCH_). A short with notable changes appears in each
[Release](https://github.com/magicDGS/ReadTools/releases).
All the changes can be found in the
[CHANGELOG](https://github.com/magicDGS/ReadTools/blob/master/CHANGELOG.md), which is based on
[Keep a Changelog](http://keepachangelog.com/en/1.0.0/).

The meaning of each entry is user-based:

- `Fixed`: bug fixes. A _PATCH_ release will be released just after their inclussion; if several bugs are reported in the same timeframe, a _PATCH_ bump might include several fixes.
- ` Security`: fixes related with vulnerabilities. A _PATCH_ release will be released just after their inclussion; if several bugs are reported in the same timeframe, a _PATCH_ bump might include several fixes.
- `Added`: new functionality compatible with previous versions. They increase the _MINOR_ version.
- `Changed`: rarely, we would include incompatible functionality (e.g., remove tools - see below). As they increase the _MAJOR_ version, we try to minimize this changes. If the changes were related with beta tools this changes bumps the _MINOR_ version.
- `Deprecated`: production/beta tools (non experimental) that are not longer supported. They would exists until a _MAJOR_ version is released, but they are not supported and will be removed.
- `Removed`: tools removed. For production/beta tools, they were must be `Deprecated` befor and they would bump the _MAJOR_ version. For experimental tools, they might be removed without previous deprecation.

## API versioning

There is no implicit versioning for the developer. Nevertheless, we add a `Developer` entry for refactoring and changes in the API to help downstream users to track breaking changes.