# Security Research Portfolio

Smart contract security work by **Víctor Reyes Cazorla**.
Solidity · Foundry · EVM

[![CI](https://github.com/victorreyescaz/security-research-portfolio/actions/workflows/ci.yml/badge.svg)](https://github.com/victorreyescaz/security-research-portfolio/actions/workflows/ci.yml)

Each engagement here has the analysis, a write-up for every finding that can be
published, and the code with Foundry tests you can run yourself. If something
is described here, there is a test that shows it.

## Engagements

| Engagement | Type | Scope | Findings | Severity | Status |
|---|---|---|---|---|---|
| [HackChain](engagements/2026-08-hackchain/) | Security review, my own findings | 14 contracts, ~4,200 LoC Solidity | 12, found by me | 🟠 4 High · 🟡 6 Medium · 🟢 2 Low | 8 published · 4 under remediation |
| [HackToken](engagements/2026-09-hacktoken-remediation/) | Remediation of a third-party audit | 1 contract, 130 LoC Solidity | 10, found by Itish Audit Company | 🟠 2 High · 🟢 3 Low · 🔵 3 Informational · 2 Gas | 10 verified · re-review pending |

## Independent Security Research

### Findings summary

| 🔴 Critical | 🟠 High | 🟡 Medium | 🟢 Low | 🔵 Informational / Insights | **Total** |
|---:|---:|---:|---:|---:|---:|
| 1 | 0 | 1 | 1 | 0 | **3** |

### Track record

| Severity | Audit Competitions |
|---|---:|
| 🔴 Critical | 1 |
| 🟠 High | 0 |
| 🟡 Medium | 1 |
| 🟢 Low | 1 |
| 🔵 Informational / Insights | 0 |

### Validated findings

| Type | Protocol category | Ecosystem | Language | Severity |
|---|---|---|---|---|
| Audit Competition | Derivatives / Perpetuals | EVM | ![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat&logo=solidity&logoColor=white) | 🔴 Critical |
| Audit Competition | Derivatives / Perpetuals | EVM | ![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat&logo=solidity&logoColor=white) | 🟡 Medium |
| Audit Competition | Derivatives / Perpetuals | EVM | ![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat&logo=solidity&logoColor=white) | 🟢 Low |

## How I work

A patch landing does not close a finding. It is closed when the original
exploit stops reproducing *for the right reason*, and there is a regression
test that fails if the behaviour ever comes back.

I also check the report itself. Every finding handed to me was tested against
what the code actually does before I changed a line, and in HackToken that
check changed how the highest-severity finding was fixed.

Every finding I report is reproduced first with a Foundry proof of concept,
written to pass against the vulnerable code so that a green test states exactly
what the contract does. Severity is argued in each write-up, not asserted.

→ [Disclosure policy](about/disclosure-policy.md)

## Stack

- **Languages**: Solidity
- **Testing**: Foundry (`forge test`), proof-of-concept exploits, regression
  tests, fuzzing and invariant runs
- **Focus areas**: access control and role consistency, state ownership across
  modules, reward accounting, deployment-time invariants

## Permissions and licensing

This work is published with the written permission of HackChain, the client
that commissioned it, on one condition: a finding is published once it is
resolved, in full, and nothing is published about a finding that is still
open. That is why some engagements here show fewer proofs of concept than
findings. Third-party audit reports belonging to other firms are not
redistributed here. Where this repository covers findings from an external
audit, those findings are credited to their authors and described in my own
words.

- My own work (write-ups, proof-of-concept tests and regression tests) is MIT
  licensed, see [`LICENSE`](LICENSE).
- Client contract source remains the property of its owner and is included only
  so the tests compile and run. Its presence here does not relicense it.
- Vendored dependencies (OpenZeppelin Contracts, forge-std) keep their own
  licenses and copyright.

## Contact

victorreyes.caz@gmail.com · [GitHub](https://github.com/victorreyescaz) · [LinkedIn](https://www.linkedin.com/in/v%C3%ADctor-reyes-cazorla-75361b10b/)
