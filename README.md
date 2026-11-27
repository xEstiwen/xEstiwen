# Estiwen

Software engineer. I write small Go tools for security work and everyday development, with tests, CI and honest READMEs.

## Projects

| Project | What it does |
|---|---|
| [nullpaste](https://github.com/xEstiwen/nullpaste) | Zero-knowledge pastebin with deniable encryption. The browser encrypts with AES-GCM, the server only stores ciphertext. Single static binary. |
| [unmask](https://github.com/xEstiwen/unmask) | Statically peels obfuscation off PowerShell command lines and lists the indicators. Executes nothing. |
| [ignorecheck](https://github.com/xEstiwen/ignorecheck) | Finds source files that `.gitignore` is hiding from the repository. |
| [issue-scout](https://github.com/xEstiwen/issue-scout) | Ranks open-source issues that are unassigned and have no pull request attached. |
| [pr-radar](https://github.com/xEstiwen/pr-radar) | One table for the pull requests you have open upstream, with the ones that need you first. |

## Upstream contributions

A pull request stays marked open until it is merged.

| Project | Contribution | PR |
|---|---|---|
| [getsops/sops](https://github.com/getsops/sops) | `sops unset` panicked on a string key into a list. It now returns an error, with a regression test. | [#2360](https://github.com/getsops/sops/pull/2360) (open) |

## How I work

- Small changes with tests, linted and checked in CI on Linux, macOS and Windows
- Reproduce a bug before fixing it, and read a project's contribution rules before sending anything
- Semantic versions, a changelog and checksums for what I release

## Contact

Open an issue on any repository.
