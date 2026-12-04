# Review assets

Static images for the comments that Cillco's AI code review, AI security review and compiler and
analyzer report post on pull requests. GitHub loads comment images anonymously, so they are served from this public
repository through GitHub Pages:

```
https://cillco-technology.github.io/review-assets/v1/<file>.svg
```

The repository holds only these images. Do not add code, configuration or data.

## Files in `v1/`

| File | Use |
|---|---|
| `banner-code-passed.svg` | Code review header, gate passed |
| `banner-code-blocked.svg` | Code review header, gate blocked |
| `banner-security-items.svg` | Security review header, items to check |
| `banner-security-clear.svg` | Security review header, no findings |
| `sev-critical.svg`, `sev-high.svg`, `sev-medium.svg`, `sev-low.svg`, `sev-nitpick.svg` | Severity pills |
| `rule.svg` | Gold divider between severity groups |
| `mark.svg` | Small Cillco mark in the footer |
| `banner-analyzers-passed.svg` | Compiler and analyzer report header, build passed |
| `banner-analyzers-failed.svg` | Compiler and analyzer report header, build failed |
| `banner-analyzers-clean.svg` | Compiler and analyzer report header, no findings |
| `sev-error.svg`, `sev-warning.svg`, `sev-note.svg`, `sev-none.svg` | SARIF level pills for the analyzer report |
| `banner-coverage-up.svg` | Coverage report header, line coverage increased |
| `banner-coverage-down.svg` | Coverage report header, line coverage decreased |
| `banner-coverage-unchanged.svg` | Coverage report header, line coverage unchanged |
| `banner-coverage-no-baseline.svg` | Coverage report header, no target-branch measurement to compare with |
| `banner-coverage-incomplete.svg` | Coverage report header, this run's coverage is incomplete |
| `trend-up.svg`, `trend-down.svg`, `trend-unchanged.svg`, `trend-na.svg` | Change pills for the coverage report |
| `meter-0.svg` … `meter-100.svg` | Coverage bars in 5 % steps for the coverage report; round the value down to the step |

## Style

Cillco palette: dark green `#14322c`, green `#176b58`, mint `#70c7aa`, logo gold `#cd9d4d`,
ink `#17221f`. Severity fills: Critical `#a23b32`, High `#965d24`, Medium `#cd9d4d`,
Low `#315f8c`, Nitpick `#6f7674`. All text is drawn as Inter
(SIL Open Font License) glyph outlines, because images loaded in a comment cannot use web
fonts; each path keeps its text in a `<title>`. The banners embed
the white Cillco logo from `source/cillco-logo-white.png`.

## Changing an image

Published files are referenced by comments that already exist, so never change a file in
`v1/` in a way that changes its meaning. Add a new version folder (`v2/`) for a redesign and
point the review workflows at it.
