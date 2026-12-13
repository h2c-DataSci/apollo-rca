# Security Policy

## Reporting a Vulnerability

Please report security vulnerabilities through GitHub private vulnerability reporting.

1. Open this repository on GitHub.
2. Open the **Security** tab.
3. Choose **Report a vulnerability**.
4. Describe the issue, how to reproduce it, and the impact.

Do not open a public issue or pull request for a vulnerability. Please give a reasonable time to fix it before any public disclosure.

## Secret scanning

- 2026-12-13: gitleaks runs on every push and pull request (`.github/workflows/gitleaks.yml`, `.gitleaks.toml`). Two narrow allowlists exist: the vendored Transformers.js bundle and the dummy `apiKey` fixture in `rca.test.mjs` (rule `generic-api-key` only). No real secret was found.
