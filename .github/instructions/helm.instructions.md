---
applyTo: "k8s-rightsizer-helm/**"
---

# Helm changes

- Check related flags and defaults in `cmd/main.go`, chart values and
  environment overrides, `templates/job.yaml`, and the README. Update the
  directly affected surfaces together, without changing defaults implicitly.
- Preserve the Job hook, storage, and service-account behavior unless the task
  explicitly changes them. Grant only the RBAC permissions the application
  needs; do not broaden cluster access as a shortcut.
- Validate the changed chart with `helm lint` and `helm template`, using the
  applicable local or dev values and explicit image values when needed. Inspect
  rendered arguments, volumes, and RBAC as appropriate. Report missing tools or
  validation that cannot run; do not deploy to a cluster for validation.
