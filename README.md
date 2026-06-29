# github-profile-readme-doctor

[![CI](https://github.com/funnyhcat-dotcom/github-profile-readme-doctor/actions/workflows/ci.yml/badge.svg)](https://github.com/funnyhcat-dotcom/github-profile-readme-doctor/actions/workflows/ci.yml)
[![runtime](https://img.shields.io/badge/runtime-node%2018%2B-brightgreen)](https://nodejs.org/)
[![license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

`github-profile-readme-doctor` is a zero-dependency CLI that audits GitHub profile README files for first-impression quality.

It checks for:

- clear first-screen headline
- what you build / specialize in
- featured projects/tools section
- project table with “Try it” or usage column
- runnable commands such as `npx ...`
- contact links and external profiles
- tech stack / domain keywords
- badges
- placeholder wording and localhost/example links
- direct GitHub repository links
- strict-mode CTA, current focus, and license posture hints

## Quick start

```bash
npx github-profile-readme-doctor README.md --profile strict --fail-on-warning
```

## CLI

```text
github-profile-readme-doctor <README.md> [options]

Options:
  --profile <basic|strict>       Audit profile (default: basic)
  --format <text|json|markdown>  Output format (default: text)
  --fail-on-error                Exit non-zero when errors are found
  --fail-on-warning              Exit non-zero on warnings or errors
```

## Why people use it

Your profile README is often the first page people see before clicking a project. This tool helps make that page clear, clickable, and professional.

## Exit codes

- `0`: audit completed and passed selected failure mode
- `1`: audit completed but failed `--fail-on-error` or `--fail-on-warning`
- `2`: invalid CLI usage or unreadable file
