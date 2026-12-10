---
applyTo: ".github/workflows/**"
---

# GitHub Actions changes

- Keep permissions scoped to the minimum needed at workflow or job level.
  Pin third-party actions to full commit SHAs and retain version comments.
- Treat PR content, event fields, artifacts, and logs as untrusted. Pass event
  data through environment variables rather than interpolating it into shell
  code. Do not execute untrusted PR code in a job with write credentials or
  secrets, including via `pull_request_target` or `workflow_run`.
- Check the actual trigger, base branch, secret availability, and job
  permissions, including Dependabot-specific restrictions. Do not silently
  change which branches are updated or merged.
- Validate workflow syntax with `actionlint` when available and report any
  validation not run. Do not weaken vulnerability checks or required checks to
  make a workflow pass.
