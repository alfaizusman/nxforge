# Security Policy

## Supported versions

Only the latest version of the workflow on the `main` branch is supported.

## Reporting a problem

If you find a security issue in this repository's workflow or
documentation — for example, a way secrets could leak into logs or
artifacts — please report it privately to the repository owner through
GitHub rather than opening a public issue with details that could be
abused.

**Never include any of the following in an issue, pull request, or report:**

- Your `prod.keys` or any other keys
- Download links for game dumps (`BASE_URL`, `UPDATE_URL`, or similar)
- Game files or built IPAs
- GitHub tokens, passwords, or other credentials

Reports containing those will be closed and the content removed.

## Using this workflow safely

- Keep your dump download links and `prod.keys` in GitHub Secrets only.
  Never commit them to the repository.
- Run your own builds in a private fork. In a public repository, workflow
  logs and artifacts — including the built IPA — may be visible to others.
- Review any changes to the workflow, and to the upstream NXNative code it
  clones, before running them with your secrets. Do not run untrusted
  forks or branches with your secrets configured.
- Rotate your download links if you believe they have been exposed.
