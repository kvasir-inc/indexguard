# Remediation Log

- **Baseline:** `e041c60`
- **Current increment:** #2 / AC1 / `README.md` only. This log does not claim completion of #2 or epic #1.

| Finding | Evidence | Change in this increment | Status |
|---|---|---|---|
| README evidence labels name websites or sweeps without claim-level locators. | REG-005–REG-012 | Unsupported `[E]` labels removed or marked UNVERIFIED; claim inventory and required source fields added. | Done for README; other documents pending. |
| BFS wording says the state “prescribes” the product schema. | REG-006; official BFS “Rolle des BFS” and “Nutzung der BFS-Resultate” | Replaced with the sourced limitation: general recommendations, no BFS responsibility for application, contracting parties choose index/method. | Corrected in README; cross-document sweep pending. |
| Competitor absence is stated as fact without a reproducible search protocol. | REG-005 and REG-008 | Replaced the README competitor-absence section with an explicit verification hypothesis. | Corrected in README; other documents pending. |
| Financial and operating figures could be read as established facts. | REG-009–REG-010 and REG-014 | Register classifies them as INTERNAL/UNVERIFIED; Paddle fee marked for verification. | Classification done; formula correction remains #4. |
| Wargame consensus depends on unavailable internal artifacts. | REG-013 | Marked PROVENANCE-MISSING; score remains an internal heuristic, not market validation. | Logged; artifact resolution pending #2/#9. |
| Sibling reuse and overlap claims exceed the available evidence. | REG-018–REG-019 | Verified only the sibling repository’s current documentation-only contents; removed the README zero-overlap assertion. | Corrected in README. |
| Legal statements need article-level primary sources. | REG-001–REG-004 and REG-015–REG-017 | Registered as UNVERIFIED; no legal conclusion is approved by this increment. | Pending #5. |

## Validation in this increment

- `git diff --check`: passed.
- Relative Markdown links in the three changed files: **14 checked, 0 missing targets**.
- Official BFS guidance URL used for REG-006: HTTP 200 and relevant text read on 2026-12-31.
- README evidence-label sweep: no unsupported `[E]`/`[E-COMP]` label remains; the remaining `[E-PRIMARY]` points to the reviewed BFS guidance.
- Mermaid blocks were not edited. A full Markdown/Mermaid validation remains pending under #10; no validator result is claimed here.

## Explicitly not done

- No claim-level inventory yet for the other six documents.
- No competitor, legal, BSV, Paddle, or GCP claim is approved merely because a homepage is named.
- No financial formula, K1 protocol, security/privacy design, MADR, or arc42 artifact is completed here.
- No documentation CI or other tooling was added.
