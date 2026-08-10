# Security policy

Echo Guardian Beta is ECHO's private-cluster fleet health and remediation control plane. It
holds an approval-gated queue for automatic code, deployment, repository, creation, and
resurrection actions, so protecting its authentication boundary, idempotency guarantees, and
approval gate takes priority over feature velocity.

## Supported version

Security fixes target the current `main` branch and the currently deployed release. Historical
commits are retained for evidence and are not patched in place.

## Report a vulnerability

Do not open a public issue for a suspected vulnerability. Send a private report to
`security@echo-op.com` with:

- affected revision or endpoint;
- reproduction steps and expected impact;
- whether the unauthenticated `/health` route, an approval-gated action, or a credential
  boundary may be involved;
- safe contact details for follow-up.
