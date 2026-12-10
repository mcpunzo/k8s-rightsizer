# Repository guidance

K8s-Rightsizer reads Excel recommendations and modifies Kubernetes Deployments
and StatefulSets. Changes to resizing can affect running workloads.

- Preserve the existing pre-checks, dry-run behavior, rollout monitoring,
  rollback, and resize events unless an intentional change is requested.
- Keep workload and container strategies distinct, and prevent concurrent
  updates to the same workload. Propagate cancellation and surface errors.
- Use the existing Kubernetes client interfaces, fake clients, and focused
  tests. Check success, failure, and rollback paths when relevant; run
  `go test -race` on affected packages when concurrency changes.
- Keep CLI flags, Helm values and templates, and user documentation aligned.
  Keep Kubernetes RBAC permissions and GitHub Actions permissions minimal.
- Use `go.mod` as the Go version source. Run focused tests first. `make test`
  runs `clean`, which removes `bin/`; inspect the workspace before using it.
- Never access or modify a real Kubernetes cluster, push changes, or merge a PR
  without authorization. Prefer PRs targeting `develop` unless the task
  specifies another base. Respect required checks and human review.
- When creating commits, use Conventional Commits and a valid DCO
  `Signed-off-by` trailer. Follow the repository's PR template and report
  actual test results.
