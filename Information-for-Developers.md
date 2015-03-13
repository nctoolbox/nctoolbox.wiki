## Branching

For development we have the following branches:

- `master`: Release branch (_hopefully_) containing our releases.
- `integration`: Mostly stable branch for testing changes before they are merged into _master_. This branch gets merged into master on releases.
- `develop`: Where new, breaking change development is taking place.

## Git Hook

If you are a developer, and are contributing, we use a git hook to include release info in nctoolbox. To use the hook (on Mac or Linux) do the following:

- Create the file `nctoolbox/.git/hooks/pre-commit`.
- Add the following: 
```bash
#!/usr/bin/env bash

NC_COMMIT=$(git rev-parse --short HEAD)
NC_BRANCH=$(git rev-parse --abbrev-ref HEAD)
NC_MODDATE=$(git --no-pager log -1 --format=%cd --date=short)
NC_DESCRIBE=$(git describe --tags)

cat > "cdm/nctoolbox-version.txt" << EOL
GIT COMMIT:   $NC_COMMIT
GIT BRANCH:   $NC_BRANCH
GIT DATE:     $NC_MODDATE
GIT DESCRIBE: $NC_DESCRIBE
EOL

git add "cdm/nctoolbox-version.txt"
```
- Don't forget to make it executable with `chmod u+x pre-commit`
    