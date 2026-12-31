# Remediation Log

- **Baseline:** `e041c60`
- **Current increment:** #2 / AC1 / all seven documents at bounded claim-group level. Formal AC1 review is pending; this log does not claim completion of epic #1 or the substantive work in #3–#10.

| Finding | Evidence | Change in this increment | Status |
|---|---|---|---|
| Legacy evidence labels name websites or sweeps without claim-level locators. | REG-005–REG-017 and REG-024–REG-054 | Unsupported labels downgraded across all seven documents; bounded claim groups and required source fields registered. | Inventory complete; verification remains pending except explicit VERIFIED rows. |
| BFS wording says the state “prescribes” the product schema. | REG-006; official BFS “Rolle des BFS” and “Nutzung der BFS-Resultate” | README now states the sourced limitation: general recommendations, no BFS responsibility for application, contracting parties choose index/method. | Corrected in README; cross-document substantive review remains #5/#9. |
| SLI is incorrectly defined as a special-trade index. | REG-022–REG-023; official BFS SLI page | MARKET_POTENTIAL now defines SLI as the Swiss Wage Index and separates definition from clause suitability. | Corrected in MARKET_POTENTIAL. |
| Competitor and prevalence absence is stated without a reproducible protocol. | REG-005, REG-008, REG-025, REG-034, REG-038, REG-047, REG-052 | Competitor-absence statements are explicit hypotheses; prevalence wording is bounded to available dossier sources, not proof of absence. | Downgraded; bounded search protocols remain pending. |
| Financial and operating figures could be read as established facts. | REG-009–REG-014, REG-026, REG-029–REG-033, REG-039, REG-046 | Classified as INTERNAL or UNVERIFIED; external BSV/Paddle inputs separated from planning projections. | Classification done; formula correction remains #4. |
| Wargame consensus depends on unavailable internal artifacts. | REG-013 and REG-050–REG-054 | Marked PROVENANCE-MISSING; score remains an internal heuristic, not independent or customer validation. | Logged; artifact resolution pending #9. |
| Sibling reuse and overlap claims exceed the available evidence. | REG-018–REG-020 and REG-028–REG-033 | Verified only the sibling repository’s current documentation-only contents; reuse, workload, and overlap claims remain unverified. | README corrected; other documents downgraded. |
| Legal statements need article-level primary sources. | REG-001–REG-004, REG-015–REG-017, REG-027, REG-035, REG-040, REG-048, REG-051–REG-053 | Registered as UNVERIFIED; no legal conclusion is approved by this increment. | Pending #5. |
| Internal consensus, round, charter, and docket files are referenced but unavailable. | REG-013 and REG-050–REG-054 | Dead file references replaced with explicit artifact-unavailable labels. | No dead file links remain; provenance resolution pending #9. |

## Validation in this increment

- `git diff --check`: passed.
- Tracked Markdown files checked: **9**.
- Relative Markdown links checked: **77**, with **0 missing targets**.
- Code-fence markers checked: **10**, balanced.
- Legacy evidence-label lines remaining after this log update: **0**.
- Dead internal-file references matching the original filenames: **0**.
- Evidence-register structure: **54 unique IDs**, no gaps, expected table column counts, and explicit coverage for all seven documents.
- Official BFS guidance and SLI URLs: HTTP 200; relevant text read on 2026-12-31.
- Minimal documentation CI passed on earlier head `f9204a6`: https://github.com/kvasir-inc/indexguard/actions/runs/52977610538 . The current head must pass again before review/merge.
- External URL/content verification and semantic Mermaid review remain pending under #10; the minimal CI checks links, whitespace, and fence balance only.

## Explicitly not done

- No external claim is approved merely because a homepage is named; only explicit VERIFIED register rows are approved, within their stated limits.
- No financial formula, canonical scope, K1 protocol, security/privacy design, MADR, or arc42 artifact is completed here.
- No actual K1 work, legal sign-off, product code, deployment, release, or tag is included.
- The PR remains draft until the current head is clean and the AC1 increment receives formal review.
