# Contributing

Thank you for improving Echo Guardian Beta. This is a public, proprietary fleet-control project:
contributions are welcome for review, but repository visibility does not grant a general use or
redistribution license.

## Development path

1. Open an issue describing the fleet-health invariant or operator journey being improved.
2. Create a focused branch from current `main`.
3. Add a failing test before changing an authentication, idempotency, approval-gate, or
   scheduled-job boundary.
4. Keep remediation actions approval-gated; automatic mutation of fleet state is not acceptable.
5. Run the complete local verification suite (`pytest`) before opening a pull request.
6. Open a pull request using the repository template and include exact test output.

## Pull-request requirements

- No secrets, customer evidence, private keys, personal data, or generated runtime databases.
- No stubs, placeholders, skipped security checks, or self-asserted readiness.
- Public behavior and deployment changes include documentation and negative-path tests.
