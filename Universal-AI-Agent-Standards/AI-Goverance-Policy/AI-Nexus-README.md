# AI Nexus governance v1.0.0 — proposed starter release

## Start here
- `docs/AI-Governance-Policy.pdf` and `.md`: human policy (15 domains).
- `config/`: machine-readable baseline and control catalog.
- `agents/`: proposed, disabled agent manifests. No actual access granted.
- `schemas/`: JSON Schema for agent definitions.
- `policies/` and `tests/`: OPA Rego starter authorization and unit tests.
- `prompts/`: copy/paste instructions for platforms without a policy gateway.
- `runtime/`: generated OPA data; regenerate after YAML changes.
- `deploy/`: integration requirements, not deployment automation.

## Local validation (Python 3 and OPA 1.x)
From repository root:
```sh
python -m pip install -r requirements.txt
python scripts/build_data.py
opa check --strict policies/ tests/
opa test policies/ tests/ runtime/data.json -v
```

All manifests are disabled and E0 by design. Do not enable them or upgrade enforcement labels until the relevant controls are actually implemented. The example Rego permits only scoped reads and vetted light/TV execution at E2/E3; all other operations (including D2/D3 and approval-based actions) are denied. The gateway must authenticate and construct every input field; never accept agent-supplied security assertions. Treat absent, undefined, erroneous or non-true decisions as deny.

The human policy is broader than this starter implementation. Approval validation/replay prevention, actual resource budgets, audit integrity, credential revocation, kill switch state and stopping in-flight actions are integration requirements, not supplied services. Resource names are illustrative exact identifiers; map actual canonical targets in the gateway. Agent settings and thresholds are proposals, not verified existing configurations.

Use a private Git repository, protected main branch, owner review, CI schema/Rego checks and signed versioned releases. Never commit credentials, runtime secrets, personal data or logs. Keep emergency state separate from Git releases. Commercial platforms may not support external enforcement; record exceptions and restrict capabilities accordingly.

Validation status: YAML/JSON and agent schemas validated during export; Rego test suite supplied but OPA executable was unavailable in the export environment, so compilation and tests have not been run. No production deployment performed.
