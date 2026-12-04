# Privacy Shield

Litmus protects commercially sensitive values as well as personal information. Raw and scaled records never leave the private data plane.

## Disclosure rules

| Destination | Allowed by policy | Never sent |
|---|---|---|
| AWS Bedrock (LLM) | Opaque aliases, approved semantics, coarse profiles and validation summaries, fixed error codes | Raw or masked rows, individual forecasts, sensitive original names, exact restricted metrics, private documents |
| Web search | Generic domain and task queries, approved public links | Company or customer names, proprietary problem details, data-derived values |
| Aetherion | Authorized run status, review requests, safe findings, approved history | Raw datasets, unrestricted model artifacts, local report contents |
| Memsy | Approved, generalized lessons with safe provenance and scope | Raw rows, private facts, exact metrics, unapproved feedback |
| Logs and traces | Local outbound audit (no credentials), safe infrastructure counters | Raw stdout, stack traces, secrets, unfiltered external traces |

## Enforcement

The controls are enforced by infrastructure and code, not by prompts.

**Isolation**
- The Agent host cannot read data files.
- The Data Service runs on an internal network with no unrestricted internet access.
- Compute containers run with no network, no secrets, non-root users, read-only inputs and an isolated writable output directory. They have no Docker socket and have CPU, RAM and time limits.
- Pinned dependencies are installed before network access is disabled.

**Validation**
- Tool names, argument schemas, dataset IDs, stage and project authorization are checked on every call.
- Only allowlisted expressions are compiled.
- Arbitrary file and path access, extension installation and untrusted SQL are disabled. The SQL parser is defense in depth, not a sandbox.

**Safe outputs**
- A trusted profiler and verifier compute results independently.
- Raw results, notebook images, stdout and exceptions remain private.
- Errors are returned as enumerated codes, and statistics only as fixed, approved summaries.
- Unknown schemas or policies fail closed.

**Disclosure ledger**
- A central ledger tracks disclosure across all workers and destinations.
- Small groups are suppressed (proposed threshold k ≥ 10), and permitted statistics are bucketed or rounded.
- Arbitrary filters and overlapping requests are rejected, unique queries are capped, and repeated answers are cached.

**Payload scanning**
- Serialized outbound payloads are scanned for forbidden fields, planted canaries and known sensitive literals.
- User feedback and retrieved documents are sanitized as well.
- External tracing and telemetry are disabled; logs are kept locally and protected, and UI views are redacted.

## Threat model

Threats considered include:

- malicious uploaded headers and web content (prompt injection)
- code exfiltration and output encoding
- differencing attacks
- misconfigured tools
- cross-project access
- log leaks

## Limitations

- The disclosure controls are heuristics. They are not differential privacy.
- They don't guarantee protection against every inference attack, covert channel or compromised host.
- Formal differential privacy is future work. It first needs a defined privacy unit, contribution bounds, sensitivity and a composition model.
