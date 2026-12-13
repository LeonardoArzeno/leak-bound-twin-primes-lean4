# The Leak Bound for the Twin-Prime Sum in Lean 4

**Author:** Leonardo Arzeno ([ORCID: 0009-0006-0536-4673](https://orcid.org/0009-0006-0536-4673))

Preprint and Lean 4 sources of:

> **The Leak Bound for the Twin-Prime Sum in Lean 4, Assuming Lichtman's Bilinear Estimate at Shift 2 and Bombieri–Vinogradov for μ, with Twin Primes under a Long Elliott–Halberstam Hypothesis** (version 1.1.0, December 13, 2026)

**Zenodo:** all versions [10.5281/zenodo.25138966](https://doi.org/10.5281/zenodo.25138966).

| Version | Date | Zenodo DOI | Commit of the files |
| --- | --- | --- | --- |
| 1.1.0 | 2026-12-13 | [10.5281/zenodo.25150768](https://doi.org/10.5281/zenodo.25150768) | [`fa6be25aa0e3`](https://github.com/LeonardoArzeno/leak-bound-twin-primes-lean4/tree/fa6be25aa0e3d45b85b95302acfb224e20629a3e) |
| 1.0.0 | 2026-12-12 | [10.5281/zenodo.25138967](https://doi.org/10.5281/zenodo.25138967) | [`d653bc01e4b8`](https://github.com/LeonardoArzeno/leak-bound-twin-primes-lean4/tree/d653bc01e4b85c992c0619bc74730938d80d0631) |

Each Zenodo record holds the PDF, the LaTeX source, and a zip that is `git archive` of `README.md`,
`eh_longa/` and `cota_vazamento/` at the commit of its files.

| Version | Zenodo file | Size (bytes) | md5 |
| --- | --- | --- | --- |
| 1.1.0 | `Leak_Bound_Twin_Primes_Lean4.pdf` | 707162 | `6a628dc116f903e3a199c4aad6d191bd` |
| 1.1.0 | `Leak_Bound_Twin_Primes_Lean4.tex` | 43188 | `2a940e88c959a026e87667523c43dccc` |
| 1.1.0 | `Lean4_sources_eh_longa_cota_vazamento.zip` | 192429 | `db2c27365e6ab83d1b5ef62044a0c78a` |
| 1.0.0 | `Leak_Bound_Twin_Primes_Lean4.pdf` | 699465 | `811029da8fd832ab9fcc5bb4795a6de3` |
| 1.0.0 | `Leak_Bound_Twin_Primes_Lean4.tex` | 41087 | `15614c432d4bca6304a41f17880fda38` |
| 1.0.0 | `Lean4_sources_eh_longa_cota_vazamento.zip` | 189466 | `c454d297638b3502a543d25180892adc` |

## Changes in version 1.1.0

- New Lean file `cota_vazamento/VazamentoAssintotica.lean`: the Hardy–Littlewood asymptotic
  `Σ_{n≤N} Λ(n)Λ(n+2) = 𝔖N + o(N)` under the same three hypotheses, as a separate theorem
  (`assintotica_EHL_H1_H2`; `assintotica_da_cota` for an arbitrary profile `χ`). In version 1.0.0
  this was Remark 1.4(a), not a separate declaration.
- Title: "Formally Verified in Lean 4: …" became "in Lean 4, Assuming …", so that the two
  hypotheses (H1) and (H2) are not read as verified statements.
- The abstract and the new Section 7 of the preprint declare the use of an AI assistant (below).
- Section 2: a remark on why finite numerical data do not test `EHLonga c`, and a more precise
  description of how (H1) is read from Lichtman's paper.

## What is proved

For a cut `h` put `g_h = h * μ`. Since `Λ = log * μ`, the twin-prime sum splits exactly as
`Σ_{n≤N} Λ(n)Λ(n+2) = Σ_{n≤N} Λ(n) g_{log−h}(n+2) + Σ_{n≤N} Λ(n) g_h(n+2)`
(the *dials* and the *leak*; Lean `gemeos_exato`). The cut is
`h_N(k) = log k · χ(log k / (log(N+2))^c)`.

All statements below are Lean 4 theorems, with no `sorry`, depending only on the axioms
`propext`, `Classical.choice`, `Quot.sound`.

| Lean theorem | Statement | Hypotheses |
| --- | --- | --- |
| `gemeos_exato` | the identity above, for every cut `h` | none |
| `mostradores_BV` | ramp dials `= 𝔖N + o(N)` at the Bombieri–Vinogradov level | none |
| `mostradoresHL_suave` | smooth dials `= 𝔖N + o(N)` | `EHLonga c`, `0 < c < 1` |
| `vazamento_pequeno`, `cota_do_vazamento` | the leak is `o(N)` (leak bound), for every bounded `χ` vanishing on `[1, ∞)` | `BilinearLichtman`, `BVMoebius`, `0 < c < 1/6` |
| `chiCorte_*` | the profile `χ₀(s) = 1 − S(4s − 5/2)`, `S` = Mathlib's `Real.smoothTransition`, has the properties the dial theorem needs | none |
| `assintotica_EHL_H1_H2` | `\|Σ_{n≤N} Λ(n)Λ(n+2) − 𝔖N\| ≤ ηN` for every `η > 0` and large `N` | `EHLonga c`, `BilinearLichtman`, `BVMoebius`, `0 < c < 1/6` |
| `gemeos_EHL_H1_H2` | for every `M` there is a prime `p ≥ M` with `p + 2` prime | same |
| `contagem_EHL_H1_H2` | `#{n ≤ N : n, n+2 prime} · log²(N+2) ≥ (𝔖 − η) N` for large `N` | same |

`EHLonga`, `BilinearLichtman` and `BVMoebius` are Lean propositions that appear as explicit
hypotheses of the theorems; they are not axioms, and none of them is proved in Lean.

- `EHLonga c` — Bombieri–Vinogradov in the class −2 at level `x·exp(−(log x)^c/2)`: a conjecture.
- `BilinearLichtman` — the shift-2 form of the bilinear estimate that J. D. Lichtman obtains from
  Lemma 6.2 and Propositions 8.2 and 9.1 of arXiv:2611.28392 (not refereed); the transfer from
  shift 1 to shift 2 is in Section 3 of [Paper 11](https://doi.org/10.5281/zenodo.24781316).
- `BVMoebius` — Bombieri–Vinogradov for μ with weight τ₄, the inequality of Lichtman's Lemma 5.4,
  which he derives from Murty–Vatwani, J. Ramanujan Math. Soc. 33 (2018), Proposition 3.

The preprint states every hypothesis with its exact source, and says where the identification of a
hypothesis with a published estimate is a reading of the source rather than a formal statement.

## Contents

- `paper/Leak_Bound_Twin_Primes_Lean4.pdf`, `paper/Leak_Bound_Twin_Primes_Lean4.tex` — the preprint.
- `eh_longa/` — 5 Lean files, 3,121 lines, 151 theorems, namespace `MostradoresEHLonga`: the
  identity, the singular series, the dial theorems, `EHLonga`, the passage to twin primes.
  `log_compilacao.txt` is the compilation record; `confere_enunciados.py` checks the definitions
  numerically at N = 10⁶ (output in `confere_enunciados_saida.txt`).
- `cota_vazamento/` — 30 Lean files, 9,434 lines, 335 theorems, namespace `CotaDoVazamento`: the
  leak bound (Vaughan's identity with the rough Möbius function, Ramaré identity, Type I, Type II,
  exceptional integers, parameters, dyadic summation), the profile `χ₀`, the twin-prime
  corollaries and the asymptotic. Compilation records: `compila_final.log` (28 files),
  `compila_chi.log` (`VazamentoChi.lean`) and `compila_assintotica.log` (`VazamentoAssintotica.lean`).

The `LEIA_PRIMEIRO.md` files (in Portuguese) list the files in import order with their contents.

## Compiling

Toolchain: Lean 4 `v4.36.0`, Mathlib commit `fc4f59e`, PaperLib
([google-deepmind/formal-papers](https://github.com/google-deepmind/formal-papers)) commit `73c76b4`.
In a Lake project with these dependencies, build `+PaperLib.NumberTheory.LSeries.MoebiusDirichlet`
once. In each `compila.sh`, set `R` (and `E` in `cota_vazamento/compila.sh`) to the folder paths and
the `cd` line to the Lake project. Then compile every file with `bash compila.sh -m File.lean`, in
the order of each `LEIA_PRIMEIRO.md`, `eh_longa` first (the `cota_vazamento` files import
`CorteSuave`). The option `-m` writes the module so that the next file can import it.

## Use of an AI assistant

The Lean code and the preprint were written with the AI assistant Claude (Anthropic), in sessions
directed by the author; see Section 7 of the preprint. The Lean kernel checked every proof; the
identification of the hypotheses with their sources is not formalized.

## License

`cc-by-4.0`, as on the Zenodo record.
