# Estiwen

Software engineer. I build small tools for security work and everyday development.

- I care about code that is tested, linted and honest about its limits
- I reproduce a bug before I fix it, and read a project's contribution rules before I send anything
- Right now: sending fixes upstream, and maintaining the tools below

## Projects

**[nullpaste](https://github.com/xEstiwen/nullpaste)**
Zero-knowledge pastebin with deniable encryption. The browser encrypts, the server only stores ciphertext.
Burn-after-read is a single atomic claim, tested with many concurrent readers. The threat model and crypto design are written down.

**[unmask](https://github.com/xEstiwen/unmask)**
Peels obfuscation off PowerShell command lines and lists the indicators. Static only, nothing is executed.

**[ignorecheck](https://github.com/xEstiwen/ignorecheck)**
Finds source files that `.gitignore` is hiding from the repository. Written after an unanchored ignore rule silently removed my own source directories from a published repository.

**[issue-scout](https://github.com/xEstiwen/issue-scout)**
Ranks open-source issues that are unassigned and have no pull request attached. It reads the comments, so issues that someone already offered to take, or that a maintainer called intentional, drop down the list.

**[pr-radar](https://github.com/xEstiwen/pr-radar)**
One table for the pull requests you have open upstream, with the ones that need you first.

All of them are tested and linted in CI on Linux, macOS and Windows, scanned with `govulncheck`, and released with checksums.

## Upstream

| Project | Change | PR |
|---|---|---|
| [getsops/sops](https://github.com/getsops/sops) | `sops unset` panicked on a string key into a list, it now returns an error | [#2360](https://github.com/getsops/sops/pull/2360), open |

## Contact

Open an issue on any repository.
