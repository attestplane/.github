# attestplane/.github

This is the GitHub organization profile repository for the
[Attestplane](https://attestplane.com) organization.

The `profile/README.md` file in this repo is automatically rendered as
the public landing page at <https://github.com/attestplane>.

Maintainers: do not put substantive Attestplane source code here — this
repo is **brand / marketing only**. Source code repositories will land
in the org once M5 launch (2026-08-15) approaches and the relevant
patent + trademark filings are complete.

## Repositories planned (post-M5)

| Repo | Status | License (planned) | Description |
|---|---|---|---|
| `attestplane/attestplane` | private until M5 | Apache 2.0 | Core substrate (BLAKE3 audit chain + Auditor API + helpers) |
| `attestplane/cp-client` | private until M5 | Apache 2.0 | TypeScript client for Attestplane Control Plane (ADR-0069) |
| `attestplane/express-audit` | not yet | Apache 2.0 | `install_auto_audit` for Express (customer-signal-gated) |
| `attestplane/nestjs-audit` | not yet | Apache 2.0 | `install_auto_audit` for NestJS (customer-signal-gated) |
| `attestplane/attestplane-enterprise` | private permanent | Proprietary | Commercial multi-tenant control plane (open-core boundary) |

See the [PROJECT_SHIPPED.md] in the substrate repo for the M5
readiness state, and the commercial strategy document for the
open-core boundary rationale (`~/Documents/attestplane/COMMERCIAL_STRATEGY_2026-05-16.md`
in maintainer's local machine, soon to be ADR-0070).

## Contact

- Website: <https://attestplane.com>
- Email: contact@attestplane.com
- Security disclosures: [SECURITY.md](./SECURITY.md)
