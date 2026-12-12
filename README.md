# gostarter

The starting files of a new Go command-line program that is built with the spec-driven process. Nothing else.

`template/` holds the files a new repo begins with: its `AGENTS.md`, README, licence, build and lint configuration, release configuration and install script. It holds no code, stories or design; those are written later, through the process. It holds no agent skills either; they are copied from their masters when the repo is made.

## Making a new repo from it

1. Create the new folder and `git init` it on `main`.
2. Copy everything in `template/` into it, dot files included.
3. Replace the placeholders in every copied file:
   - `__NAME__`: the program's name, which is also the repo's name and the binary's.
   - `__OWNER__`: the GitHub account or organization the repo lives under.
   - `__YEAR__`: the current year, for the licence.
   - `__SUMMARY__`: one paragraph in `AGENTS.md` saying what the program is for.
4. Check that no placeholder is left: `grep -rn '__[A-Z]*__' .` prints nothing.
5. Copy in the agent skills, then make the first commit.

## Releasing a program made from it

The program's `AGENTS.md`, Releasing, says how. In short: tag `vX.Y.Z` on `main` and push the tag; the workflow in `.github/workflows/release.yml` builds Linux and macOS binaries for amd64 and arm64 with GoReleaser and publishes a GitHub release; `install.sh` installs a release into `~/.local/bin`.

## Licence

MIT. See `LICENSE`.
