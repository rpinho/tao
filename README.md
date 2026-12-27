# tao: Terence Tao's Table of Constants Contributions

![Terence Tao's Table of Constants: 28 Merged PRs and 44 Certified Records](assets/social_preview.png)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

Open-science hub indexing **44 certified records** for Terence Tao's [`teorth/optimizationproblems`](https://github.com/teorth/optimizationproblems) Table of Optimization Constants: **28 merged pull requests**, **5 live open pull requests**, and **11 certified pull requests in queue**.

For the original master math archive (October-November 2026 certificates, arXiv conjecture packets, and `PAPER.md`), see **[`rpinho/math-certificates`](https://github.com/rpinho/math-certificates)**.

Every recent certificate is backed by a pinned standalone certificate repository, dual zero-shared-code verifiers (`python3 -O`, `ast.Assert == 0`, strict negative controls), an independent blind clean-room adversarial referee audit (`VERDICT: ACCEPT`), and `scripts/check_pages.py` with 0 errors and 0 warnings.

---

## Summary Counts

| Status | Count | Scope |
|---|---:|---|
| **Merged into `teorth/optimizationproblems`** | **28** | Oct to Dec 2026 (including 160-digit, 240-digit, and 250-digit certified bounds) |
| **Live Open PRs on `teorth/optimizationproblems`** | **5** | `#1562` (`16a`), `#1573` (`88b`), `#1575` (`24a`), `#1581` (`41a`), `#1582` (`83a`, 707 certified digits) |
| **Certified in Submission Queue** | **11** | All 11 have pinned public certificate repos and blind referee `ACCEPT` |
| **Total Certified Records** | **44** | Verified under `CC-BY-4.0` |

---

## 1. Merged Pull Requests (28)

| PR | Merged | Constant | Summary | Certificate Repo |
|---:|---|---|---|---|
| [#1563](https://github.com/teorth/optimizationproblems/pull/1563) | 2026-12-27 | `59a` | Certify 250-decimal-digit upper bound (`[Pin2026-59a]`) | [`c59a-bidisc-bohr-250d-cert`](https://github.com/rpinho/c59a-bidisc-bohr-250d-cert) |
| [#1559](https://github.com/teorth/optimizationproblems/pull/1559) | 2026-12-27 | `21c` | Improve lower bound to 240 certified decimal places (`[Pin2026-21c]`) | [`c21c-240d-cert`](https://github.com/rpinho/c21c-240d-cert) |
| [#1554](https://github.com/teorth/optimizationproblems/pull/1554) | 2026-12-27 | `21b` | Improve lower bound for `C_21b` to 160 certified decimal digits | [`c21b-epstein-dbn`](https://github.com/rpinho/c21b-epstein-dbn) |
| [#1552](https://github.com/teorth/optimizationproblems/pull/1552) | 2026-12-27 | `108a` | Improve lower bound for `C_108a` to `1.08199675454` (two-band disjoint-CRT) | [`c108a-granville-lumley`](https://github.com/rpinho/c108a-granville-lumley) |
| [#614](https://github.com/teorth/optimizationproblems/pull/614) | 2026-12-08 | `3c` | Lower bound `1.6748942113071162302168908054267773235*` (two-law 71+71 point base-71 entropy construction) | [`math-certificates`](https://github.com/rpinho/math-certificates) |
| [#613](https://github.com/teorth/optimizationproblems/pull/613) | 2026-12-08 | `3a` | Lower bound `1.214181425095*` (projected two-variable semigroup cyclic compression) | [`math-certificates`](https://github.com/rpinho/math-certificates) |
| [#517](https://github.com/teorth/optimizationproblems/pull/517) | 2026-12-05 | `41b` | Candidate upper bound `1727/1000 = 1.727*` using Kirschenman's two-angle relaxation | [`math-certificates`](https://github.com/rpinho/math-certificates) |
| [#502](https://github.com/teorth/optimizationproblems/pull/502) | 2026-12-05 | `13b` | Candidate lower bound `8367/10000 = 0.83670*`, and Tomar's `0.8366*` row | [`math-certificates`](https://github.com/rpinho/math-certificates) |
| [#499](https://github.com/teorth/optimizationproblems/pull/499) | 2026-12-05 | `68` | Candidate lower bound `4519/10000 = 0.4519*` refining Kirschenman's certificate | [`math-certificates`](https://github.com/rpinho/math-certificates) |
| [#492](https://github.com/teorth/optimizationproblems/pull/492) | 2026-12-01 | `89c` | Drop the asterisk on `0.000033123924116` (independent replay on `#308`) | [`math-certificates`](https://github.com/rpinho/math-certificates) |
| [#491](https://github.com/teorth/optimizationproblems/pull/491) | 2026-12-01 | `70a` | Drop the asterisk on `1.20194336` (two independent replays) | [`math-certificates`](https://github.com/rpinho/math-certificates) |
| [#347](https://github.com/teorth/optimizationproblems/pull/347) | 2026-11-29 | `22b` | Candidate limiting bound `7.087559024*` (stacked on `#342`) | [`math-certificates`](https://github.com/rpinho/math-certificates) |
| [#328](https://github.com/teorth/optimizationproblems/pull/328) | 2026-11-29 | `38` | Candidate unrefereed `2.6275696*` lower bound from span-18 bridges | [`math-certificates`](https://github.com/rpinho/math-certificates) |
| [#317](https://github.com/teorth/optimizationproblems/pull/317) | 2026-11-29 | `30` | Candidate `10.42*` lower bound conditional on Norton v3 (stacked on `#313`) | [`math-certificates`](https://github.com/rpinho/math-certificates) |
| [#306](https://github.com/teorth/optimizationproblems/pull/306) | 2026-11-29 | `91a` | Lower bound `0.265988*` by canonical alignments, forbidden words and Walsh statistics | [`math-certificates`](https://github.com/rpinho/math-certificates) |
| [#294](https://github.com/teorth/optimizationproblems/pull/294) | 2026-11-29 | `44` | Candidate upper bound `1.9916994577*` with `R4 = 22`, `R6 <= 107` and `R7 <= 227` | [`math-certificates`](https://github.com/rpinho/math-certificates) |
| [#310](https://github.com/teorth/optimizationproblems/pull/310) | 2026-11-23 | `42a` | Explicit value `1/2 + 2^-4096*` for Biró's strict lower bound | [`math-certificates`](https://github.com/rpinho/math-certificates) |
| [#308](https://github.com/teorth/optimizationproblems/pull/308) | 2026-11-23 | `89c` | Lower bound `0.000033123924116*` by exact flag-algebra certificates | [`math-certificates`](https://github.com/rpinho/math-certificates) |
| [#307](https://github.com/teorth/optimizationproblems/pull/307) | 2026-11-23 | `89b` | Upper bound `0.001648970526*` by a binary Cayley step graphon | [`math-certificates`](https://github.com/rpinho/math-certificates) |
| [#373](https://github.com/teorth/optimizationproblems/pull/373) | 2026-11-22 | `8a` | `C8 = 2 / log gamma_1`, a corollary of OpenAI's 7/8 quasi-Riemann hypothesis | [`math-certificates`](https://github.com/rpinho/math-certificates) |
| [#311](https://github.com/teorth/optimizationproblems/pull/311) | 2026-11-22 | `57c` | Record Wikström's bounds and a candidate unrefereed `0.61230*` lower bound | [`math-certificates`](https://github.com/rpinho/math-certificates) |
| [#300](https://github.com/teorth/optimizationproblems/pull/300) | 2026-11-22 | `10a` | Record Heilman-Jones-Malavolta `1.773` and Peng `1.77987164` (literature entries) | [`math-certificates`](https://github.com/rpinho/math-certificates) |
| [#259](https://github.com/teorth/optimizationproblems/pull/259) | 2026-10-26 | `70` | Finite lower bound `1.20194336*` and cube-ball limit `exp(1/(2e))` | [`math-certificates`](https://github.com/rpinho/math-certificates) |
| [#258](https://github.com/teorth/optimizationproblems/pull/258) | 2026-10-26 | `44` | Upper bound `4.3576549226*` via a degree-three local-weight cap | [`math-certificates`](https://github.com/rpinho/math-certificates) |
| [#251](https://github.com/teorth/optimizationproblems/pull/251) | 2026-10-26 | `42` | Upper bound `0.6888863712*` for Turan's pure power-sum constant | [`math-certificates`](https://github.com/rpinho/math-certificates) |
| [#239](https://github.com/teorth/optimizationproblems/pull/239) | 2026-10-26 | `68` | Lower bound `0.432*` for Korenblum's constant | [`math-certificates`](https://github.com/rpinho/math-certificates) |
| [#229](https://github.com/teorth/optimizationproblems/pull/229) | 2026-10-18 | `82` | Improved upper bound `0.2534449*` (essential minimum of the Zhang-Zagier height) | [`c82-height-certificate`](https://github.com/rpinho/c82-height-certificate) |
| [#227](https://github.com/teorth/optimizationproblems/pull/227) | 2026-10-18 | `86` | Improved upper bound `1.8117251*` (Schur-Siegel-Smyth trace constant) | [`c86-trace-certificate`](https://github.com/rpinho/c86-trace-certificate) |

---

## 2. Live Open Pull Requests (5)

| PR | Constant | Summary | Pinned Certificate Repo |
|---:|---|---|---|
| [#1562](https://github.com/teorth/optimizationproblems/pull/1562) | `16a` | Certify 250-decimal-digit two-sided enclosure (`[Pin2026-16a]`) | [`c16a-bgw-250d-cert`](https://github.com/rpinho/c16a-bgw-250d-cert) |
| [#1573](https://github.com/teorth/optimizationproblems/pull/1573) | `88b` | Certify 250-decimal-digit upper bound (`[Pin2026-88b]`) | [`c88b-bounded-prime-gaps-250d-cert`](https://github.com/rpinho/c88b-bounded-prime-gaps-250d-cert) |
| [#1575](https://github.com/teorth/optimizationproblems/pull/1575) | `24a` | Certify 26-decimal-digit degree-12 upper bound `<= 6.83832318514839444340893749*` (`[Pin2026-24a]`) | [`komlos-c24a-deg12-cert`](https://github.com/rpinho/komlos-c24a-deg12-cert) |
| [#1581](https://github.com/teorth/optimizationproblems/pull/1581) | `41a` | Certify 250-decimal-digit lower bound `> 2.219531668871*` (`[Pin2026-41a]`) | [`c41a-moving-sofa-250d-cert`](https://github.com/rpinho/c41a-moving-sofa-250d-cert) |
| [#1582](https://github.com/teorth/optimizationproblems/pull/1582) | `83a` | Certify 707-decimal-digit two-sided enclosure for Wirsing's constant (`[Pin2026-83a]`) | [`c83a-wirsing-707d-cert`](https://github.com/rpinho/c83a-wirsing-707d-cert) |

---

## 3. Certified Records in Submission Queue (11)

All 11 entries below have passed dual zero-shared-code verification (`python3 -O`, `ast.Assert == 0`), blind clean-room adversarial refereeing (`VERDICT: ACCEPT`), and `scripts/check_pages.py` (0 warnings), and are queued for staggered submission to `teorth/optimizationproblems`:

| Constant | Summary | Pinned Certificate Repo |
|---|---|---|
| `51a` | Certify 250-decimal-digit lower bound (`[Pin2026-51a]`) | [`c51a-erdos-maxterm-250d-cert`](https://github.com/rpinho/c51a-erdos-maxterm-250d-cert) |
| `80a` | Certify 250-decimal-digit two-sided Gardner root bracket (`[Pin2026-80a]`) | [`c80a-ising-perceptron-250d-cert`](https://github.com/rpinho/c80a-ising-perceptron-250d-cert) |
| `48a` | Certify 250-decimal-digit two-sided enclosure (`[Pin2026-48a]`) | [`c48a-subgaussian-convex-250d-cert`](https://github.com/rpinho/c48a-subgaussian-convex-250d-cert) |
| `116a` | Certify 250-decimal-digit lower bound `> 1.444230751526*` (`[Pin2026-116a]`) | [`c116a-lieb-oxford-250d-cert`](https://github.com/rpinho/c116a-lieb-oxford-250d-cert) |
| `41b` | Certify 250-decimal-digit lower bound `> 1.644955218*` (`[Pin2026-41b]`) | [`c41b-ambidextrous-sofa-250d-cert`](https://github.com/rpinho/c41b-ambidextrous-sofa-250d-cert) |
| `114a` | Certify 250-decimal-digit upper bound `< 0.691660273123*` (`[Pin2026-114a]`) | [`c114a-pleijel-square-250d-cert`](https://github.com/rpinho/c114a-pleijel-square-250d-cert) |
| `40a` | Certify 250-decimal-digit upper bound `< 1.176280818260*` (`[Pin2026-40a]`) | [`c40a-lehmer-mahler-250d-cert`](https://github.com/rpinho/c40a-lehmer-mahler-250d-cert) |
| `17c` | Certify 250-decimal-digit lower bound `> 1.845223651646*` (`[Pin2026-17c]`) | [`tao-c17c-sawin-cert`](https://github.com/rpinho/tao-c17c-sawin-cert) |
| `102d` | Certify 250-decimal-digit lower bound `> 0.836357445379*` (`[Pin2026-102d]`) | [`tao-c102d-icosahedron-cert`](https://github.com/rpinho/tao-c102d-icosahedron-cert) |
| `8a` | Certify 250-decimal-digit lower bound `> 0.755106061432*` (`[Pin2026-8a]`) | [`tao-c8a-zero-free-cert`](https://github.com/rpinho/tao-c8a-zero-free-cert) |
| `55a` | Certify 250-decimal-digit witness-tree cutoff `< 3.047766083833573977*` (`[Pin2026-55a]`) | [`c55a-acyclic-chromatic-250d-cert`](https://github.com/rpinho/c55a-acyclic-chromatic-250d-cert) |

---

## Verification Standard & License

1. **Dual zero-shared-code verifiers:** Every new certificate repo ships two independent verifiers (e.g., high-precision `python-flint` Arb ball arithmetic plus a clean-room pure-Python integer-interval verifier under `python3 -O`, `ast.Assert == 0`) with explicit negative controls verifying that perturbed certificates are rejected.
2. **Asterisk convention (`*`):** Following `teorth/optimizationproblems` policy, unrefereed AI-assisted bounds are marked with `*` until independently replayed by a third party.
3. **License:** Released under **Creative Commons Attribution 4.0 International ([CC-BY-4.0](LICENSE))**.

```bibtex
@misc{pinho2026tao,
  author       = {Pinho, Ricardo},
  title        = {Certified Contributions to Terence Tao's Table of Optimization Constants},
  year         = {2026},
  howpublished = {\url{https://github.com/rpinho/tao}},
  note         = {ORCID: 0009-0006-2744-2599. Upstream table: https://github.com/teorth/optimizationproblems}
}
```

**AI Tooling Disclosure:** Certificate search, interval-arithmetic verifiers, and documentation were developed with AI coding and research assistants under human direction, with every bound verified deterministically by standalone code and independent adversarial review.
