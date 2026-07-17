<p align="center">
  <img src="https://raw.githubusercontent.com/StackwiseTechnologiesLtd/git-recap/main/docs/logo.svg" alt="git-recap logo" width="72" height="69" />
</p>

# homebrew-tools


Homebrew tap for [Stackwise Technologies](https://github.com/StackwiseTechnologiesLtd) CLI tools.

This repository hosts [Homebrew](https://brew.sh) formulae so you can install and upgrade our tools with a single command. It is the canonical install source for packages published under the Stackwise org.

---

## Quick start

```bash
brew tap StackwiseTechnologiesLtd/tools
brew trust StackwiseTechnologiesLtd/tools   # required by modern Homebrew
brew install git-recap
```

> **Why `brew trust`?** Recent Homebrew versions only load formulae from third-party taps you have explicitly trusted. Trusting this tap allows `brew install` / `brew upgrade` for formulas listed below.

Verify the install:

```bash
git-recap --help
brew test git-recap
```

---

## Available formulas

| Formula | Description | Source |
|---------|-------------|--------|
| [`git-recap`](#git-recap) | Aggregate local Git commit messages for daily standups | [StackwiseTechnologiesLtd/git-recap](https://github.com/StackwiseTechnologiesLtd/git-recap) |

More tools will be added here as they are released.

---

## git-recap

<p align="center">
  <img src="https://raw.githubusercontent.com/StackwiseTechnologiesLtd/git-recap/main/docs/logo.svg" alt="git-recap" width="56" height="53" />
</p>


`git-recap` is a lightweight, zero-dependency Bash CLI that reads your local `.git` history and turns recent commits into a standup-ready summary.

- Works entirely offline — no SSH keys, tokens, or network access
- Groups commits into Features, Fixes, Docs, Refactors, Tests, Performance, Chores, and Other
- Supports single-repo, multi-repo, and parent-folder scanning

### Install / upgrade

```bash
brew install git-recap
brew upgrade git-recap
```

### Useful commands

```bash
git-recap                          # current repo, or scan cwd subdirs
git-recap project-a ~/code/app     # specific targets
git-recap --today                  # since midnight
git-recap --yesterday              # yesterday only
git-recap --week                   # last 7 days
git-recap --plain                  # paste into Slack / notes
git-recap --summary-only           # standup block only
git-recap --flat                   # raw commit list
git-recap -h                       # full help
```

Full documentation: [git-recap README](https://github.com/StackwiseTechnologiesLtd/git-recap#readme)

---

## How this tap works

Homebrew maps tap names to GitHub repositories:

| Brew command | Resolves to |
|--------------|-------------|
| `brew tap StackwiseTechnologiesLtd/tools` | `github.com/StackwiseTechnologiesLtd/homebrew-tools` |

Formulas live under `Formula/`:

```text
homebrew-tools/
├── Formula/
│   └── git-recap.rb
└── README.md
```

Each formula points at a tagged source archive from the corresponding project repo (for example `v0.1.0.tar.gz`) and pins an exact `sha256` checksum.

---

## Updating formulas after a release

When a tool ships a new version:

1. Tag and publish the release in the source repo (e.g. `v0.2.0`).
2. Compute the archive checksum:

   ```bash
   curl -sL https://github.com/StackwiseTechnologiesLtd/<repo>/archive/refs/tags/vX.Y.Z.tar.gz \
     | shasum -a 256
   ```

3. Update `url` and `sha256` in `Formula/<name>.rb`.
4. Push to `main` on this tap.
5. Users run:

   ```bash
   brew update
   brew upgrade <formula>
   ```

### Local smoke test before pushing

```bash
brew reinstall --build-from-source Formula/git-recap.rb
brew test git-recap
```

Or, after the tap is published:

```bash
brew update
brew reinstall git-recap
brew test git-recap
```

---

## Troubleshooting

### `Refusing to load formula ... from untrusted tap`

Trust the tap once:

```bash
brew trust StackwiseTechnologiesLtd/tools
```

### `sha256 mismatch`

The tagged archive changed after the formula was published, or the formula points at the wrong tag. Recompute the checksum from the live tag URL and update the formula.

### Formula installs but command not found

Ensure Homebrew’s prefix is on your `PATH`:

```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

### Outdated Xcode / CLT errors

Homebrew may refuse installs if Xcode or the Command Line Tools are too old for your macOS. Update Xcode from the App Store (or install/update the CLT), then retry.

---

## Contributing

- Keep one formula per file under `Formula/`.
- Prefer tagged GitHub source archives over `HEAD` installs.
- Always pin `sha256`.
- Prefer `uses_from_macos` for common system tools (e.g. `git`) when the formula only shells out to them at runtime.
- Include a `test do` block that exercises `--help` or a similar smoke check.

Issues and PRs are welcome on this repo or on the individual tool repositories.

---

## Related repositories

- [git-recap](https://github.com/StackwiseTechnologiesLtd/git-recap) — source for the `git-recap` formula
- [Stackwise Technologies](https://github.com/StackwiseTechnologiesLtd) — organization

---

## License

Individual tools keep their own licenses (see each source repository). Formulae in this tap are provided for packaging/distribution via Homebrew.
