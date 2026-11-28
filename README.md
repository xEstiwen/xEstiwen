# Estiwen

Software engineer. I write small tools for security work and everyday development, with tests, CI and honest READMEs.

## Projects

| Project | What it does | Worth knowing |
|---|---|---|
| [nullpaste](https://github.com/xEstiwen/nullpaste) | Zero-knowledge pastebin with deniable encryption. The browser encrypts, the server only stores ciphertext. | Burn-after-read is a single atomic claim, tested with many concurrent readers. Threat model and crypto design are written down. |
| [unmask](https://github.com/xEstiwen/unmask) | Peels obfuscation off PowerShell command lines and lists the indicators. | Static only, nothing is executed. Indicators are defanged by default. |
| [ignorecheck](https://github.com/xEstiwen/ignorecheck) | Finds source files that `.gitignore` is hiding from the repository. | Written after an unanchored ignore rule silently removed my own source directories from a published repository. |
| [issue-scout](https://github.com/xEstiwen/issue-scout) | Ranks open-source issues that are unassigned and have no pull request attached. | Reads the comments, so issues that someone already offered to take, or that a maintainer called intentional, drop down the list. |
| [pr-radar](https://github.com/xEstiwen/pr-radar) | One table for the pull requests you have open upstream, with the ones that need you first. | One GraphQL request per run. |

All of them are tested and linted in CI on Linux, macOS and Windows, scanned with `govulncheck`, and released with checksums.

## Upstream contributions

A pull request stays marked open until it is merged.

| Project | Contribution | PR |
|---|---|---|
| [getsops/sops](https://github.com/getsops/sops) | `sops unset` panicked on a string key into a list. It now returns an error, with a regression test. | [#2360](https://github.com/getsops/sops/pull/2360) (open) |

## How I work

- Small changes with tests
- Reproduce a bug before fixing it, check that nobody is already on it, and read a project's contribution rules before sending anything
- Semantic versions, a changelog and checksums for what I release

## Contact

Open an issue on any repository.
