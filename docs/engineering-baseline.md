# Cognivanta Engineering Baseline

Use this baseline for small, repeatable improvements across Cognivanta repositories.

## Minimum standard

- Every product repo should have a clear README.
- Changes should go through a pull request, preferably draft until ready.
- Add issue templates when the repo receives operational or product work.
- Add a minimal CI check for active code repos.
- Keep deployment instructions close to the code.
- Avoid new dependencies unless they reduce risk or manual work.

## Review rules

- No secrets in code, docs, or workflow files.
- No production changes without explicit intent.
- Prefer the smallest change that improves clarity or reliability.
- Document the validation command when a repo has one.
- Keep workflows simple and readable.
