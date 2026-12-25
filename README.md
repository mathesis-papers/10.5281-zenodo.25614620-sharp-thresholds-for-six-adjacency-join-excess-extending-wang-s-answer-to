# Sharp thresholds for six-adjacency join excess. Extending Wang’s answer to the leading-constant question of Khan, Hayat and Haidar

**Authors:** Haobo Ma, Wenlin Zhang

We extend Wang’s answer (aiXiv:2612.08527v1, 22 December 2026, Theorems 1 and 3) to the open question of Khan, Hayat and Haidar (arXiv:2612.29991v1, §9, p. 30) on the leading constant of the join excess, which is 1/12 for six-adjacency dimension. Among graphs of six-adjacency dimension at most s, the largest finite increase on adding a universal vertex is one plus the maximum number of edge-disjoint four-cliques on s points for every integer s ≥ 19. At s = 18 the increase reaches 24, one more than this rule predicts. Wang’s eventual numerical formula holds from 20 onwards and gives 28 instead of 26 at 19. We prove both thresholds by counting uncovered points and constructing circulant graphs on the basis vertices.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25614621](https://doi.org/10.5281/zenodo.25614621)
- Concept DOI: [https://doi.org/10.5281/zenodo.25614620](https://doi.org/10.5281/zenodo.25614620)
- License: CC-BY-4.0
- Version: 1
- Mathesis record: [six-adjacency-join-excess](https://mathesis-omega-research.apps.chrono-ai.fun/papers/six-adjacency-join-excess?version=1)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Sharp thresholds for six-adjacency join excess. Extending Wang’s answer to the leading-constant question of Khan, Hayat and Haidar. Mathesis, version 1. https://doi.org/10.5281/zenodo.25614621

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/d4be9587c2488c788d2607621bdd708d84c649f8/D5/S3/Combinatorics/Graph/Distances/SixAdjacency/ExtremalExcess.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/d4be9587c2488c788d2607621bdd708d84c649f8/D5/S3/Combinatorics/Graph/Distances/SixAdjacency/ExtremalExcess.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
