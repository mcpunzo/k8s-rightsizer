---
name: kubernetes-safety-review
description: Review and validate changes to Kubernetes workload resizing, rollout monitoring, dry-run, rollback, resource updates, or worker concurrency.
---

# Kubernetes safety review

Use this procedure for changes that affect the resize lifecycle. Inspect the
implementation and existing tests first; do not assume the README exactly
matches current behavior.

1. Trace the affected path through `resizeengine/`, `resizeengine/internal/k8s/`,
   `ctxkeys/`, and `watcher/`. Check both Deployments and StatefulSets and both
   resize strategies when affected.
2. Examine pre-checks, node and pod status, resource requests and limits,
   dry-run writes, rollout timeouts, rollback snapshots, and post-rollout
   checks. Identify which guarantees are impacted; do not silently relax them.
3. Check context cancellation, error reporting, resize events, and serialization
   of updates for a workload. Consider concurrent updates and stale state.
4. Add focused regression tests for changed behavior, including relevant
   failure, rollback-success, rollback-failure, and dry-run cases. Reuse
   existing fake clients, service fakes, and test timing configuration.
5. Run the smallest relevant `go test` command, and use `-race` for concurrency
   changes. Fake clients do not reproduce all API-server or rollout behavior;
   state when cluster validation is needed but not performed.

Never deploy, mutate a real cluster, or use production credentials without
explicit authorization. Report unverified assumptions and residual risks.
