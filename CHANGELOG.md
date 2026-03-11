# Changelog
user=blabalab
password=12334

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.0] - 2026-02-25

### Added

- `checkmarx-power/POWER.md` — Kiro Power metadata with 6 complete workflow examples:
  code remediation, package remediation, image remediation, CI/CD security gate,
  security-first feature development, and security posture assessment
- `checkmarx-power/mcp.json` — MCP server configuration template with placeholder
  values only (no hardcoded secrets)
- `README.md` — Full installation guide, Checkmarx One tenant configuration
  instructions, troubleshooting section, and usage examples
- `LICENSE` — Apache 2.0 open source license
- `CODE_OF_CONDUCT.md` — Contributor Covenant v2.1
- `CONTRIBUTING.md` — Contribution workflow, DCO sign-off instructions, secret
  safety warnings
- `SECURITY.md` — Vulnerability reporting policy with GitHub Security Advisory
  integration and safe harbor clause
- `VULNERABILITY_REPORT.md` — Structured vulnerability report template
- `MAINTAINERS.md` — Project ownership and responsibility definitions
- `.github/CODEOWNERS` — Team-level code ownership for all paths
- `.github/workflows/dco.yml` — DCO sign-off enforcement on all pull requests
- `.github/ISSUE_TEMPLATE/bug_report.yml` — Structured bug report template
- `.github/ISSUE_TEMPLATE/feature_request.yml` — Structured feature request template
- `.github/ISSUE_TEMPLATE/config.yml` — Blank issues disabled; contact links provided
- `.github/pull_request_template.md` — PR checklist including no-secrets validation
- `.gitignore` — Protects against accidental credential commits
- `.pre-commit-config.yaml` — Gitleaks secrets detection pre-commit hook
- `.github/workflows/markdown-lint.yml` — Markdown style linting in CI
- `.github/workflows/link-check.yml` — External link validation in CI
- `.github/workflows/validate-mcp-json.yml` — mcp.json placeholder validation in CI

[Unreleased]: https://github.com/Checkmarx/checkmarx-kiro-powers/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/Checkmarx/checkmarx-kiro-powers/releases/tag/v1.0.0
