<!--
SPDX-FileCopyrightText: Katastima Authors

SPDX-License-Identifier: EUPL-1.2
-->

[![EUPL](https://img.shields.io/badge/licence-EUPL-blue.svg)](https://eupl.eu/)

# ARIS

<!-- ADD DESCRIPTION HERE -->

## Getting started


## Releasing

```
# Build including shadowJars, publish will deploy to a local staging repository.
./gradlew clean assemble shadowJar publish

# Release, uploading to MavenCentral and create releases on various forges.
./gradlew jreleaserRelease
```

## Contributing

The following tools are required to ensure the project stays [REUSE](https://reuse.software/) compliant.

- [`reuse`](https://github.com/fsfe/reuse-tool)
  - `$ pipx install reuse`
  - `$ pipx ensurepath`
- [`pre-commit`](https://pre-commit.com/)
  - `$ pre-commit install`

## Licensing

This repository is [REUSE](https://reuse.software/) compliant.

Generally, all "APK Scanner" specific source code is licensed under [EUPL-1.2](https://eupl.eu/).

