# Optimizr community health files

This public repository is the GitHub-native source for organization-wide
community-health files. It contains only generic governance material; never
add credentials, private topology, customer information, or internal runbooks.

Repositories without a local pull-request template inherit
[`pull_request_template.md`](./pull_request_template.md). A repository with a
local template intentionally overrides this default.

Maintainers keep the governing standard and rollout procedure in a private
operations repository.

## Files

- [`pull_request_template.md`](./pull_request_template.md) — default pull request checklist.
- [`CONTRIBUTING.md`](./CONTRIBUTING.md) — contribution and review expectations.
- [`SECURITY.md`](./SECURITY.md) — public vulnerability-reporting guidance.
- [`ISSUE_TEMPLATE/`](./ISSUE_TEMPLATE) — generic bug and feature templates.
- [`profile/README.md`](./profile/README.md) — public page shown at
  [github.com/optimizr-tech](https://github.com/optimizr-tech).
- [`workflow-templates/`](./workflow-templates) — starter workflows for Compose
  security, governance, Node projects and Python with uv.

Repository-specific requirements belong in the owning repository and may
override these defaults with a local community-health file.
