# Sanitized agent-action audit reader example

For https://github.com/paperclipai/paperclip/issues/16758.

This patch demonstrates an explicitly bounded read-only agent audit reader against upstream commit `c0f132898d2a2677312d8c72096187b27a3d9a38`. It supplies the attributed agent-action feed portion of the issue: JSON collection reads, filters and pagination, allowlisted evidence before content enrichment, audit-of-read, and next-request revocation through native membership or permission removal.

The four UUIDs in `security-audit-admission.ts` are conspicuous example policy values: home company ending `001`, reader ending `002`, target companies ending `003` and `004`. They are not live tenants or credentials. These constants limit eligibility; they grant no membership or permission. The example intentionally preserves the narrow policy shape rather than adding a generalized policy/configuration service. Upstream adoption needs an upstream-supported policy decision; this is a patch offer for review, not a claim of a general ready-to-install configuration.

Admission requires the named agent, its home company membership, an ordinary running task-bound run, a matching run header, standard scope and current target-company membership plus `audit:view_agent_actions`. User intersections and existing case privacy remain enforced. CSV export, mutation and unrelated-company access receive no added admission. Historical counts-only events remain explicitly incomplete; missing before/after values are not reconstructed.

Apply from the repository root with `git apply --check sanitized-audit-example.patch` followed by `git apply sanitized-audit-example.patch`. Reverse with `git apply --reverse sanitized-audit-example.patch`. The complete eight-path list is in `paths.tsv`.

Run the existing relevant checks from `server/`:

```
pnpm exec vitest run src/__tests__/security-audit-admission.test.ts src/__tests__/agent-action-audit-routes.test.ts src/__tests__/authz-company-access.test.ts --hookTimeout=90000
```

The hook timeout accommodates the unchanged ordinary audit suite's route import. Exact example-byte verification and test results accompany this offer. This preparation makes no production installation, live access or independent acceptance claim.

Verification of these exact example bytes: **40/40 checks pass across three test files, zero skips**. Full build and independent live acceptance are outside this focused result.
