# Curveslop, an elliptic-curve security calculator

## Preamble

With the recent vagueposting around elliptic curve weaknesses, I started an exploration of how feasible a classical break would be both in terms of raw compute as well as energy costs. 

The NSA deprecation of P-256 while still allowing P-384 (which was reiterated in their recent announcement) plays a large role in why I think this exercise is useful. I recommend looking at reduced security bits specifically in the 65-85 range where a corresponding exponential attack (if it existed) on P-384 and P-521 would prove unlikely through 2045 assuming no quantum speed up. I chose 2045 as the end date as it's 30 years after the NSA announced their deprecation for P-256,

I've included both exponential and polynomial speed ups to demonstrate how large key sizes don't help in the case of P = BQP.

The hardware section allows you to explore known compute (e.g. RTX 5090s) vs. hypothetical ASICs designed purely for key cracking. It also makes a number of broad assumptions around future GPU and ASIC capabilities.

As ChatGPT has noted in multiple places, none of the weak key scenarios included have been demonstrably proven, P-256 and secp256k1 are known to be "safe" as of the time of writing.

Treat this repo with the same due care as you might with your own LLM conversations (hence "slop"); there is a decent chance of glaring errors and or misconceptions embedded in it. This calculator doesn't explore possible quantum attacks. I welcome feedback, corrections and amendments.

## Usage

Open [index.html](index.html) in a browser. No server or libraries are required for the calculator. The methodology links in the app point to this README on GitHub; external links require internet access.

## Purpose and limitations

This is a classical cryptanalysis stress-test, not a prediction or a demonstration of an attack. It estimates the work and time to recover a complete private scalar from an exposed public key, assuming a hypothetical improvement in the elliptic-curve discrete logarithm problem (ECDLP). For a public key Q = dG, successful ECDLP recovery yields d. A signature forgery or a Square Diffie–Hellman (SQDH) result does not necessarily recover d. The model does not cover quantum-resource requirements, side channels, nonce leakage, implementation-specific attacks, concealed public keys or success probabilities. No cited result establishes a concrete reduced work factor for secp256k1 at the displayed hypothetical levels.

### Why this calculator focuses on exponential attacks

The primary motivation is NSA's [December 2, 2026 advisory](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) and its [technical guidance (PDF), pp. 1–2 and 7](https://www.aha.org/system/files/media/file/2026/12/national-security-agency-cybersecurity-advisory-immediate-actions-to-push-toward-post-quantum-december-2026.pdf). The guidance prioritizes remediation of ECC curves other than P-384 and P-521, while recommending P-384 as an interim classical option when post-quantum migration is not yet possible. P-384 is the curve explicitly listed in the CNSA 1.0 appendix; P-521 is mentioned in the inventory guidance, not separately listed as a CNSA 1.0 algorithm. The policy preference for P-384 over P-256 predates the recent AI disclosures and dates to 2015–2016.

If the underlying concern is a new, curve-general classical ECDLP attack with meaningful concrete speedup at 256 bits, continued interim reliance on larger curves is more naturally consistent with a reduced exponential work factor than a practical low-degree polynomial attack. A cube-root attack at 256 bits still requires roughly 2^42.67 (6.98 trillion) times as much work at 384 bits. A cubic polynomial attack with the same 256-bit cost requires only 3.375 times as much work at 384 bits. This contrast is why the exponential family is the main model and the polynomial family is a secondary stress test.

This is an interpretation of policy, **not evidence of NSA's knowledge of a particular algorithm**. The guidance could also reflect legacy compatibility, migration tradeoffs, a curve-specific vulnerability, a high-degree polynomial or galactic algorithm, or unchanged policy in the face of uncertainty. It does not establish the existence of a classical attack, a security-bit estimate, a minimum safe key lifetime, or P = BQP. No curve is claimed to be quantum-resistant. The hardware timeline is an illustrative projection, not an NSA compute forecast or a predicted break date.

## 1. Security strength

In the exponential family, the slider controls the modeled attack exponent α (0.1–0.5). In the polynomial family, the same numerical scale instead sets an independently assumed 256-bit work factor, with no research annotations. The visible readout is the corresponding effective security of a 256-bit curve, not its physical key length. One fewer security bit halves the modeled work. The exponential model uses the same hypothetical exponent across curves. The cubic polynomial model instead uses an independent 256-bit work calibration and a fixed degree of three. These are assumptions, not claims that a new algorithm applies equally across curves.

With ℓ the exact prime subgroup order and n = log₂(ℓ):

- Conventional optimized Pollard rho work: `W_rho = sqrt(pi/4) * sqrt(ℓ)`.
- Hypothetical candidate work: `W_candidate = 2^(α*n)`.
- Modeled work: `W = min(W_rho, W_candidate)`; effective bits `b = log2(W)`.
- Work reduction relative to baseline: `2^(log2(W_rho) - b)`.

The rho constant is from [SafeCurves](https://safecurves.cr.yp.to/rho.html), which measures average batched affine additions and includes the negation speedup. The candidate work assumes a unit constant and equivalent operations. Actual overhead, precomputation, memory costs and finite-size crossover points are unknown. A hypothetical exponent does not establish a concrete attack. No separate overhead or speedup adjustment is applied. The known additional secp256k1 automorphisms may reduce generic work by roughly another bit; they are not deducted universally or assumed to transfer to a different algorithm.

| Curve | Prime subgroup order (hex) | Rho work bits |
|---|---|---:|
| secp256k1 | `FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFEBAAEDCE6AF48A03BBFD25E8CD0364141` | 127.83 |
| P-256 (reference only) | `FFFFFFFF00000000FFFFFFFFFFFFFFFFBCE6FAADA7179E84F3B9CAC2FC632551` | 127.83 |
| P-384 | `FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFC7634D81F4372DDF581A0DB248B0A77AECEC196ACCC52973` | 191.83 |
| P-521 | `01FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFA51868783BF2F966B7FCC0148F709A5D03BB5C9B8899C47AEBB6FB71E91386409` | 260.33 |

Exact subgroup orders are stored as BigInt, with floating-point logarithms used for displayed work. P-256 is omitted from the interactive comparison because its rounded generic baseline matches secp256k1, although their mathematical structures differ. P-521's rho estimate is not its NIST 256-bit security category.

Sources: [SafeCurves base points](https://safecurves.cr.yp.to/base.html), [SEC 2](https://www.secg.org/sec2-v2.pdf), [RFC 5114](https://www.rfc-editor.org/rfc/rfc5114.html#section-2.7), [RFC 6090](https://www.rfc-editor.org/rfc/rfc6090.html#section-10), [NIST security strength](https://csrc.nist.gov/glossary/term/security_strength), [NIST SP 800-57 Part 1 Rev. 5](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final).

### Attack models

The attack-family selector separates exponential and polynomial work functions. Each family displays three selectable curve bars and remembers its own slider value. The exponential default is 85.33 bits; the independent polynomial default is 100 bits, solely for illustration. Attributed attack research annotations are visible exclusively in the exponential family. The Bitcoin puzzle records inform the security color thresholds only; they are not selectable scenarios. Changing family preserves the selected curve. Clicking a curve bar selects that curve for all downstream sections (time, cost and multiple-key recovery). All three bars and their security-bit values use the existing security color thresholds independently; downstream times use the existing duration thresholds.

Let `n = log2(ℓ)`, `n0 = log2(ℓ_secp256k1)` and `b0 = min(rhoBits(secp256k1), α*n0)`. The exponential model remains `b(n) = min(rhoBits(n), α*n)`. For the illustrative cubic model, `W_candidate(n) = 2^b0 * (n/n0)^3`, so `b(n) = min(rhoBits(n), b0 + 3*log2(n/n0))`. The cap ensures the conventional rho attack remains available. Both models agree at the reference curve if calibrated to the same effective bits. The effective-bit slider absorbs the assumed concrete overhead at 256 bits, rather than estimating an unknown polynomial constant. Its upper endpoint is capped by rho; it cannot distinguish polynomial attacks that are slower than rho at 256 bits but faster at larger sizes.

The cubic model is an intentionally simple low-degree sensitivity case. For comparison, [Roetteler et al. (2017)](https://arxiv.org/abs/1706.06752) give an ECDLP quantum circuit upper bound of `O(n^3 log n)` Toffoli gates. That is a quantum circuit count, not evidence for cubic classical ECDLP complexity or a cubic classical simulation of Shor's algorithm. Neither P = BQP nor a practical classical polynomial-time ECDLP algorithm is established by the cited research. Even a proof of P = BQP would not determine the classical degree, constants, finite-size crossover, memory use, parallelism or practical runtime. A galactic algorithm can be polynomial yet much slower than existing attacks at deployed sizes. Higher polynomial degrees and subexponential attacks are not modeled here.

At equal reference security of 256/3 bits, the cubic model adds approximately 1.755 bits at P-384 and 3.075 bits at P-521, whereas the exponential model adds 42.667 and 88.333 bits respectively. This comparison assumes the same attack applies across groups; a curve-specific result need not transfer even to another 256-bit curve.

### Scenarios

The slider is a ruler marked every two nominal security bits, with labels every 16 bits. Named attack research references (exponential family only) and major ruler labels are clickable annotations. Their positions follow the attack exponent (equivalent to 256α bits for the candidate model); the conventional endpoint is nominally 128, with the capped rho baseline displayed as 127.83 bits. The slider can be set continuously between references.

| Scale reference | α | Interpretation |
|---|---:|---|
| Today | 0.5 | Conventional rho baseline, about 127.83 bits |
| Green | 108/256 | Illustrative 108-bit estimate, not measured attack cost |
| Tux (conditional) | 0.4 | 102.4-bit asymptotic SQDH exponent; unresolved concrete costs and ECDLP implications |
| Drake / Bünz | 1/3 | 85.33-bit cube-root ECDLP conjecture; not demonstrated |

For an elliptic-curve group of order ℓ ≈ 2^n, a hypothetical cube-root attack would require work proportional to ℓ^(1/3) ≈ 2^(n/3), rather than the conventional square-root work. Thus a 256-bit curve would have 85.33 modeled work bits, a 384-bit curve 128, and a 521-bit curve 173.67. Key sizes do not change. This is a reduction in algorithmic work, not an increase in hardware throughput. It is distinct from the cube-root term in the general number field sieve for RSA factoring, whose standard heuristic complexity is exp((c+o(1)) (ln N)^(1/3) (ln ln N)^(2/3)) for modulus N. See [Aaronson’s explanation of factoring complexity](https://www.fbi.gov/video-repository/ahead-of-the-threat-podcast-s1-ep8-scott-aaronson/view).

Sources and context:

- [Justin Drake, December 3, 2026](https://x.com/drakefjustin/status/2128545577956782355), [report and context](https://unchainedcrypto.com/justin-drake-says-ai-found-an-attack-on-bitcoins-curve-tells-binance-to-migrate-asap/): explicitly speculates about a 2^(n/3) ECDLP attack or other possibilities; runtime unpublished. [Benedikt Bünz, December 4, 2026 (reported commentary)](https://cryptobriefing.com/bunz-elliptic-curve-attack-12m-cost/): discusses the same rumored cube-root complexity; not an independent confirmation or concrete attack estimate. His mining-based cost analogy is not used to calibrate this calculator.
- [Matthew Green (reported comments)](https://beincrypto.com/ai-could-break-bitcoin-wallet-math/).
- [Tux research](https://github.com/tuxxy/sqdh-list-research) and [concrete engine cost audit](https://github.com/tuxxy/sqdh-list-research/blob/main/notes/concrete-engine-cost-audit.md). Setup/decomposition and contraction costs are unresolved; the exponent is not an end-to-end ECDLP estimate.
- [Cassie Heart's related research](https://github.com/CassOnMars/rhoboat): no verified numerical preset.
- [Kaarel Kaarelson's ECDLP research](https://github.com/kaarelkaarelson/fast-ecdlp): asymptotic claims do not establish an improvement at deployed curve sizes.
- [Historical ECC analysis](https://an.dywa.ng/ecc.html): discusses speculation about a 2^84 attack on Curve25519, not a demonstrated attack on secp256k1. See also [the 2015 paper cited there](https://eprint.iacr.org/2015/1018).
- [NSA December 2, 2026 advisory](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/), [NSA PQ resource hub](https://www.nsa.gov/Cybersecurity/Post-Quantum-Cryptography-Resource-Hub/), [Filippo Valsorda's analysis](https://words.filippo.io/nsa-advisory/), [Reuters disclosure context](https://www.reuters.com/legal/litigation/us-says-ai-advances-do-not-pose-immediate-widespread-threat-encryption-2026-12-02/). Policy guidance and commentary are not evidence of a specific work-factor reduction.

### Bitcoin puzzle reference

[Bitcoin Puzzle](https://btcpuzzle.info/) and its [puzzle list](https://btcpuzzle.info/puzzles) document deliberately restricted secp256k1 private-key intervals. These are real recoveries of weak keys, not general attacks on uniformly generated 256-bit keys. As of December 4, 2026:

| Puzzle | Status | Known interval width | Work-scale interpretation |
|---|---|---:|---|
| 69 | Solved | 2^68 | Address search; at most 2^68 checks, not measured work |
| 70 | Solved | 2^69 | Public key was exposed; the interval size is not a measured 69-bit attack |
| 71 | Unsolved | 2^70 | Address-only range search, up to 2^70 checks (mean 2^69 for uniform position without replacement) |
| 135 | Solved July 28, 2026 | 2^134 | Known public key; kangaroo work on the order of 2^67 group operations |
| 140 | Unsolved | 2^139 | Known public key; kangaroo work on the order of 2^69.5 group operations |

The [verified Puzzle 135 recovery](https://mathricks.com/bpq/updates/bitcoin-puzzle-135-solved/) and [cryptanalytic record summary](https://hasitbeenpwned.com/events/ecc-btc-puzzle-135-2026/) provide the closest empirical comparison to the calculator's group-operation work proxy. The solver reported approximately 200 GPUs over five months; actual operations and hardware mix are not independently measured here. See the [puzzle FAQ](https://btcpuzzle.info/faq) for the distinction between address range scanning and interval discrete logarithms. Address checks, kangaroo steps and hypothetical new algorithm steps need not cost the same. A successful solve is also not a measurement of expected work. The largest solved address-only puzzle and the largest solved interval-DLP puzzle are different records; puzzle numbering does not equal effective security strength.

The red color threshold is set at 70 effective security bits as a rounded warning boundary, three bits (8× the work) above the roughly 67-bit theoretical work scale of the solved interval-DLP puzzle 135. Choosing 67 would more closely reflect that particular record; 70 intentionally allows a modest margin for larger computational resources and uncertainty in the work estimates. Neither is a measured security level for arbitrary full-size ECC keys. The puzzle reference informs colors in both attack families and is not a separate slider marker or attack scenario. No puzzle-solving method is assumed to transfer to the hypothetical algorithms.

### Curve-specific weaknesses

[SafeCurves criteria](https://safecurves.cr.yp.to/) cover more than ECDLP. secp256k1 passes rho and transfer criteria but its CM discriminant of −3 fails the [discriminant criterion](https://safecurves.cr.yp.to/disc.html); it also fails ladder, completeness and indistinguishability criteria. P-256 passes the discriminant criterion but fails rigidity. Curve25519 passes the listed criteria. These are not proofs of an ECDLP break.

| Curve | Rho bits | Combined twist attack bits |
|---|---:|---:|
| secp256k1 | 127.8 | 109.5 |
| P-256 | 127.8 | 120.3 |
| Curve25519 | 125.8 | 124.3 |
| P-384 | 191.8 | 191.8 |

[Twist attacks](https://safecurves.cr.yp.to/twist.html) require particular protocol conditions (e.g., unsafe processing of adversarial points in key exchange). These numbers are not deducted from public-key-only ECDLP security.

## 2. Single-key recovery time

`R = N*r`, `T1 = 2^b/R`, with N devices, r equivalent operations per device per second and T1 in seconds. A year is 365.25 days (31,557,600 seconds). The model assumes 100% dedicated capacity and ideal linear scaling, static device count and static device performance. Real-world memory, synchronization, storage and communication costs may increase elapsed time; better chips or fleet expansion could substantially shorten long-range projections. Expected work is not a deadline or success probability.

| Hardware profile | Billion equivalent steps/s | Board power proxy |
|---|---:|---:|
| RTX 5090 | 19.3 | 575 W |
| Dedicated ECC ASIC (hypothetical) | 100 | 450 W (assumed, not measured) |

The GPU figure is a developer-reported interval-search benchmark, not independently validated throughput for hypothetical ECDLP algorithms. A search step is not necessarily equivalent to a rho addition; the model assumes comparable work units solely to illustrate sensitivity. The same rate is used for every curve and both attack families, even though larger fields may make arithmetic slower and a new algorithm may have radically different operations, memory requirements or sequential dependencies. Thus the hardware and cost results are conditional equivalent-work estimates, not benchmarked runtimes or reliable bounds. In particular a polynomial-time algorithm is not necessarily efficiently parallelizable. AI tensor FLOPS and SHA-256 mining hashrate are not ECC rates. The ASIC is an invented stress-test point (5.2× the RTX 5090 proxy), not a measured or engineered chip. Equal device counts do not imply equal power, die area, cost or accessibility.

Sources: [RCKangaroo](https://github.com/RetiredC/RCKangaroo/blob/main/README.md), [historical 4090 benchmark (~8B/s)](https://github.com/morgansaul/kangaroo), [NVIDIA 4090](https://www.nvidia.com/en-us/geforce/graphics-cards/40-series/rtx-4090/), [NVIDIA 5090](https://www.nvidia.com/en-us/geforce/graphics-cards/50-series/rtx-5090/).

### NSA timeline and hardware projections

The hardware timeline slider supports every integer year from 2026 through 2045, with clickable reference marks at 2026, 2030, 2031, 2035 and 2045. The 2045 mark is the 30-year P-256 horizon inferred from the 2015–2016 NSA transition away from P-256, not an NSA deadline or security guarantee. Solid stems identify policy milestones; a dashed stem identifies the inferred horizon. 2040 remains selectable but has no special policy meaning. The 2030, 2031 and 2035 marks abbreviate the policy context below, including its exceptions and scope. The 2045 horizon is approximately thirty years after the 2015–2016 transition away from P-256, motivated by the historical planning horizon discussed in the [January 2016 NSA CNSA FAQ](https://windowsontheory.org/wp-content/uploads/2017/06/cnsa-suite-and-quantum-computing-faq.pdf#page=7). The policy timeline below also includes intervening NSA deadlines. The 2031 mandatory-use milestone is included because it concerns algorithm use rather than acquisition or equipment capability. The January 2027 acquisition milestone remains unmarked to avoid crowding the timeline. See the [October 2026 NSA FAQ, p. 17](https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/1/CSI_CNSA_2.0_FAQ_.PDF#page=17). These dates are not estimates of when ECC will be broken. NSA has not published a classical ECC-breaking compute forecast. The original P-384 policy dates to October 2016 (CNSA 1.0); CNSA 2.0 was announced in September 2022. The December 2024 FAQ (v2.1, pp. 11–12) and October 2026 FAQ (v2.2, Timeframe) set or reaffirmed the migration deadlines. On December 2, 2026, NSA advised accelerating the transition following disclosures from frontier AI companies. The advisory (pp. 1–2, 7) flags curves other than P-384/P-521 for remediation, and retains P-384 as a classical fallback when PQC is unavailable. The appendix lists P-384, not P-521, as the CNSA 1.0 curve. This does not establish that either curve is secure through any date or that the disclosed research applies to secp256k1. Larger ECC curves are not quantum-resistant.

| Preset | Policy context | Modeled years since Dec. 2026 |
|---|---|---:|
| 2026 | December 2 advisory: accelerate PQ migration immediately | 0 |
| 2027 | January 1: new NSS acquisitions compliant with CNSA 2.0 unless excepted | 1 (calendar-year snapshot; not the exact deadline) |
| 2030 | December 31: retire equipment/services unable to support CNSA 2.0, unless excepted | 4 |
| 2031 | December 31: CNSA 2.0 use mandated, unless excepted | 5 |
| 2035 | Broader quantum-resistance objective under NSM-10; NSA intends to finish sooner | 9 |
| 2040 | Unannotated model year (not an NSA deadline) | 14 |
| 2045 | Historical 30-year planning-horizon stress test (not an NSA deadline or security guarantee) | 19 |

Primary sources: [NSA December 2 press release](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/), [December advisory PDF (mirror)](https://www.aha.org/system/files/media/file/2026/12/national-security-agency-cybersecurity-advisory-immediate-actions-to-push-toward-post-quantum-december-2026.pdf), [CNSA 2.0 original 2022 announcement](https://media.defense.gov/2025/May/30/2003728741/-1/-1/0/CSA_CNSA_2.0_ALGORITHMS.PDF), [December 2024 FAQ](https://www.nsa.gov/Portals/75/documents/CNSA%20Suite%20documents%2009-2026/CSI_CNSA_2.0_FAQ_.pdf), [October 2026 press release](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/article/4615285/nsa-announces-post-quantum-cryptography-measures-to-safeguard-national-security/), [CNSA Suite program timeline](https://www.nsa.gov/resources/cnsa-suite/), [Executive Order 14412, June 22, 2026](https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/) (separate non-NSS high-impact system deadlines of 2030 for key establishment and 2031 for signatures).

**Hardware projection (our assumption, not NSA's):** [Epoch AI](https://epoch.ai/trends) reports a historical doubling of accelerator FLOP/s per watt approximately every 2.4 years (2008–2025). This is a floating-point/AI trend, not an ECC benchmark. To avoid assuming full transfer to modular arithmetic, halve its logarithmic growth rate: one doubling every 4.8 years. Apply the same illustrative trend to the GPU and dedicated ASIC, since there is no comparable measured ASIC trend. For selected elapsed years t, multiplier = `2^(t/4.8)`. The year slider selects annual snapshots using elapsed years equal to the selected year minus 2026; it does not integrate growth during an attack. GPU successor starts from the 2026 RTX 5090 (19.3B steps/s, 575 W); ASIC starts from 100B steps/s and assumed 450 W. Both retain fixed board-power proxies, so projected throughput increases at the same rate as throughput per watt for a fixed facility budget. 2026 shows the RTX 5090 and hypothetical ASIC; future presets show their projected successors. No new mathematical attack speedup, new accelerator model, additional facility power, or growing fleet is implied.

| Year | Throughput multiplier | GPU B steps/s | ASIC B steps/s |
|---|---:|---:|---:|
| 2026 | 1.000 | 19.30 | 100.00 |
| 2030 | 1.782 | 34.39 | 178.18 |
| 2035 | 3.668 | 70.79 | 366.80 |
| 2040 | 7.551 | 145.73 | 755.10 |
| 2045 | 15.545 | 300.01 | 1554.45 |

These are fixed-power sensitivity projections, not vendor roadmaps or forecasts of deployed hardware. Year labels are approximate endpoints. No hardware replacement during the estimated recovery interval is modeled; long times may overstate security if hardware or infrastructure improves. Section 3 uses the selected snapshot without applying growth twice.

### Facility and fleet presets

The single capacity dropdown offers 1, 10, 100, 500, 1,000, 5,000 and 10,000 MW of total facility power, with approximate counts of 1,000, 10,000, 100,000, 500,000, 1 million, 5 million and 10 million devices, respectively. These labels assume a nominal 500 W accelerator and 50% of facility power delivered to accelerator boards. Default: 100 MW. Device count is not independently selectable. Each hardware row displays the actual modeled device count for its own board-power assumption. Assume the remaining half of facility power is allocated to hosts, cooling, conversion and other infrastructure; this is an illustrative allocation, not measured PUE. All devices are dedicated to the workload. For a facility budget P in MW and board power w in watts, N = floor(0.5 * P * 10^6 / w). Facility capacity can exceed the boards' draw because of the floor operation. The ASIC uses an assumed 450 W board power solely to enable normalization, not an engineering estimate. Section 3 inherits the selected hardware profile's device count, facility budget and projected hardware year.

For context, [El Capitan](https://hpc.llnl.gov/hardware/compute-platforms/el-capitan) has 46,080 MI300A APUs; [Colossus scale](https://www.anthropic.com/news/higher-limits-spacex) is reported at 220,000 accelerators. These are scale analogies, not evidence of dedicated cryptanalytic capacity or equivalent GPU models. [State of AI Compute Index](https://www.stateof.ai/compute-explore/answers/largest-ai-gpu-cluster) reports larger accelerator counts, which remain uncertain. The 10 GW upper bound represents a hypothetical distributed, national-scale program, not an observed dedicated cryptanalysis facility. At continuous full facility load it would consume 87.6 TWh per year (using 365 days).


### Comparable infrastructure by capacity

The dropdown displays a linked scale reference for each selected capacity. These are public infrastructure comparisons, not estimates of dedicated cryptanalytic capability, and they do not alter any calculation. They refer to documented conditions or announcements as of December 4, 2026, regardless of the selected hardware year.

| Preset | Reference | Reported capacity and basis |
|---:|---|---|
| 1 MW | [University of Florida data center](https://www.ai.ufl.edu/ai-university/building-an-ai-university/) | 1.6 MW facility (2012 build) |
| 10 MW | [LUMI supercomputer](https://doi.org/hck2m4) | 9.3 MW maximum liquid-cooled IT load |
| 100 MW | [Core Scientific Muskogee](https://investors.corescientific.com/sec-filings/all-sec-filings/content/0001193125-26-165121/d149019dex992.htm) | 100 MW grid capacity; 70 MW IT |
| 500 MW | [Microsoft Fairwater Wisconsin](https://compute-terminal.com/datacentres/united-states) | ~480 MW facility equivalent (369 MW IT) |
| 1 GW | [Stargate Abilene](https://epoch.ai/graphs/largest-ai-data-centers-by-power-capacity) | ~1.07 GW facility equivalent (824 MW IT) |
| 5 GW | [UAE–US AI campus](https://www.reuters.com/world/middle-east/uae-revises-ai-data-center-plan-after-iranian-attacks-sources-say-2026-09-11/) | 5 GW proposed; configuration under review |
| 10 GW | [US Stargate program](https://openai.com/index/building-the-compute-infrastructure-for-the-intelligence-age/) | 10+ GW secured, not all operational |

Fairwater Wisconsin's operating IT capacity is from the December 4, 2026 Compute Terminal summary of Epoch AI data. Abilene's operating IT capacity is from Epoch AI's December 2, 2026 estimates. Both facility equivalents use a 1.3 PUE proxy (total facility power divided by IT power), not a measured site-specific PUE. LUMI's figure is the published maximum liquid-cooled IT load, not full facility power. Muskogee's figures are secured grid capacity and critical IT capacity; the [November 2026 company update](https://investors.corescientific.com/sec-filings/all-sec-filings/content/0001839341-26-000028/q3fy26earningsdeckvfinal.htm) reports the 70 MW site is billing. The UAE project is a proposal with configuration under review, and US Stargate is aggregate secured infrastructure rather than an operational single campus. The model's separate 50% accelerator-board power allocation remains unchanged.

### Specialized hardware evidence

- [Breaking ECC2K-130 (2009)](https://eprint.iacr.org/2009/541): synthesized, projected ASIC for a smaller binary-field Koblitz curve, not a modern secp256k1 benchmark.
- [Accelerating Pollard Rho with GPU Field Arithmetic on NVIDIA Blackwell (2026)](https://eprint.iacr.org/2026/2469): curve-specific performance research.
- [Special-purpose ECDLP hardware (2008)](https://doi.org/10.1145/1371579.1371580) and [FPGA modular multiplication research (2012)](https://onlinelibrary.wiley.com/doi/10.1155/2012/439021).
- Bernstein and Lange, [Safe curves for elliptic-curve cryptography](https://eprint.iacr.org/2024/1265), [§4.1, p. 11](https://opencryptology.org/2024/1265/versions/20260428T172000Z.pdf#page=11): using an Antminer S21 reference of 200 TH/s at 3,500 W, they estimate 2^18 bit operations per SHA-256 hash, 2^20 per Curve25519 addition, and hypothetical efficiency of 2^34 additions/J (~17.2B/J). At that efficiency, 2^90 additions require 2^56 J, approximately 2.28 GW averaged over one year. Their minimum subgroup-order criterion rises to 2^220 (roughly 110 work bits). This is an energy analogy, not an actual chip design or per-device throughput measurement; it does not validate the 100B/s ASIC preset.

### Carter's 100 MW comparison (December 4, 2026)

[Nic Carter's estimate](https://x.com/nic_carter/status/2128921915037294766), as reproduced in the supplied graphic, assumes 2^85 steps on P-256: $124 billion / 200 years for one modular multiplication per step, and $5.6 trillion / 9,000 years for one complete P-256 attack iteration per step. Costs include accelerator purchases and replacements, facilities, and power at $50/MWh, before financing. His assumed steps are different work units, not two equivalent hardware profiles. [Buran and Nguyen (2026)](https://eprint.iacr.org/2026/2469) report P-256 rho throughput of 1.632B iterations/s on RTX PRO 6000 Blackwell; the cited multiplication rate is approximately 73.4B/s, roughly 45 times as high. The quoted times imply roughly 83,500 GPUs, or approximately 1.2 kW total facility power per GPU (consistent with about 50% allocated to 600 W boards). These are reconstructed assumptions, not a separately verified cost model. At exact cube-root complexity 2^(256/3), multiply his rounded 2^85 times by 2^(1/3), or approximately 1.26. The RTX PRO 6000 benchmark is retained here as a comparison to Carter, not as a selectable hardware profile.

Modular multiplication is (a*b) mod p, a basic field operation. A full attack iteration usually requires several field operations and other work. [Bernstein and Lange](https://eprint.iacr.org/2024/1265) discuss batched affine point additions and [published ECC accelerator research](https://doi.org/10.1049/iet-cdt.2016.0033) illustrates dedicated modular-arithmetic hardware. An arithmetic-dominated attack could favor dedicated hardware, but no disclosed cube-root algorithm establishes the required operations, parallelism, memory demands, or ASIC speed. The 100B equivalent-steps/s ASIC preset is unchanged; do not reinterpret that number as measured full iterations or multiply it by the 45x benchmark ratio. No additional benchmark scenario is mixed into the main hardware chart.

### Display conventions

Security colors: red at or below 70 bits; amber above 70 and below 112; green 112 and above. Time colors: red below one year; amber one to below ten years; green ten years and above. The 112-bit threshold is informed by the minimum classical security strength for many current uses in [NIST SP 800-57 Part 1 Rev. 5](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final); the 70-bit boundary is a rounded empirical work-scale reference motivated by the [Bitcoin puzzle records](#bitcoin-puzzle-reference); it is not a measured general ECDLP break or a recommendation to accept 71–80-bit security. Even 80-bit security is inadequate for modern protection. The one- and ten-year boundaries distinguish short, medium and longer recovery horizons for display purposes. These colors are illustrative, not security standards or risk predictions; green does not guarantee safety. The main page omits the legends. Hardware bars are proportional to time relative to the slowest displayed profile. The curve bars share a fixed scale from zero to the conventional P-521 rho estimate (~260.33 bits). Their lengths are linear in security bits, which are logarithmic in computational work. Color reflects each curve’s effective security, not the selected attack family.

## 3. Cost to recover one key

The cost section uses each hardware profile's unrounded single-key time from Section 2, the selected facility capacity and the selected hardware year. The electricity-price slider is the only independent cost control. Both estimates use continuous full-facility electrical load, constant 2026 US dollars and static hardware for the selected year.

| Assumption | Value | Basis |
|---|---:|---|
| Electricity price | $0.01–$0.25/kWh; default $0.05/kWh | Illustrative low-cost sensitivity to high-cost industrial markets; default preserves Carter’s assumption |
| Annualized all-in facility cost | $620M per 100 MW per year | $124B / 200 years from [Carter's estimate](https://x.com/nic_carter/status/2128921915037294766); the upper estimate implies ~$622M/yr |
| Equivalent annual cost per MW (at $0.05/kWh) | $6.2M | Linear extrapolation of the preceding figure |
| Annual non-electricity cost per MW | $5,761,700 | $6.2M less $438,300 annual electricity at the default rate |

### Electricity-price sensitivity

- **$0.01/kWh ($10/MWh):** illustrative low-cost scenario, not a forecast, verified hyperscale tariff, or theoretical floor. It is roughly comparable to certain historical subsidized industrial tariffs in the Gulf.
- **$0.015/kWh:** Kuwait, rounded from 5 fils/kWh (approximately $0.016/kWh). The [Ministry of Electricity and Water statistical yearbook](https://www.mew.gov.kw/media/dm3dwvt0/%D9%83%D8%AA%D8%A7%D8%A8-%D8%A7%D9%84%D8%A7%D8%AD%D8%B5%D8%A7%D8%A1-%D8%A7%D9%84%D8%B3%D9%86%D9%88%D9%8A-%D8%A7%D9%84%D9%83%D9%87%D8%B1%D8%A8%D8%A7%D8%A1-compressed.pdf#page=114) lists commercial and industrial tariffs of 5 fils and a special productive industrial tariff of 3 fils (about $0.01/kWh). A [2025 billing table](https://menbrkuwait.com/wp-content/uploads/2025/02/Electricity-billing-tariffs-in-Kuwait-PDF.pdf) also shows 5 fils for industrial users. These are subsidized category tariffs, not confirmed offers for large computing facilities.
- **$0.035/kWh:** Qatar, rounded from $0.036/kWh (0.13 QAR/kWh) in [March 2026 business electricity data](https://www.globalpetrolprices.com/Qatar/electricity_prices/). This is a business-rate benchmark, not a dedicated large-data-center contract.
- **$0.05/kWh:** original Carter assumption and default; also a rounded reference for subsidized/delivered power at Chinese computing hubs. [Shanghai Metals Market, Nov. 2, 2026](https://news.metal.com/newscontent/MHXQZVDFVRL3D4ZO5HRCDD4TVG4XZ4P22KWKETQ-smm-computing-power-news-electricity-prices-at-the-northwest-token-factory-470-yuankwmonth) reports 0.33–0.36 CNY/kWh delivered in northwest China, approximately $0.049–0.054/kWh. [ThinkChina](https://www.thinkchina.sg/technology/chinese-tech-giants-struggle-power-ai-data-centre-boom) separately reports subsidized data-center rates of 0.35–0.36 CNY/kWh in Ulanqab, Guiyang, Qingyang and Zhongwei. These are selected hub rates, not a Chinese national average or guaranteed rates for large new loads. The same slider mark also represents Saudi Arabia: the [Saudi Electricity Company tariff schedule](https://www.se.com.sa/en/Ourservices/ColumnC/Bills-and-Consumption/ConsumptionTariffs/CT1) lists a cloud-computing tariff of 18 halalas/kWh (0.18 SAR, or $0.048/kWh), rounded to $0.05. This tariff applies to eligible cloud-computing operators; it is not a universal industrial rate.
- **$0.075/kWh:** Russian industrial benchmark, rounded from 6.23 RUB/kWh in Irkutsk in October 2026, excluding VAT. [EnergoCena / Transneftenergo](https://energocena.ru/) reports this for a 0.67–10 MW medium-voltage business customer at continuous load; national mean 9.43 RUB/kWh (~$0.114/kWh). The rate is not a quote for a hyperscale facility. Separately, [DC Market Insights](https://www.dcmarketinsights.com/data/data-centers/russia) tracks Russian data-center infrastructure and reports the deputy energy minister's September 2026 estimate of ~5 GW of grid-connected data centers nationally (not dedicated accelerator capacity).
- **$0.10/kWh:** Virginia industrial average, 9.86¢/kWh in September 2026, rounded. [EIA Electric Power Monthly, Table 5.6.A](https://www.eia.gov/electricity/monthly/epm_table_grapher.php?t=table_5_06_a), released November 24, 2026. Virginia is a major data-center market. Other EIA reference rates: Texas 6.99¢, New Mexico 6.18¢, national average 9.52¢.
- **$0.13/kWh:** EU very large non-household consumers (Eurostat band IG, ≥150 GWh/year), H1 2026, excluding VAT and recoverable taxes. €0.1128/kWh converts to $0.132 at the period-average exchange rate. [Eurostat nrg_pc_205](https://ec.europa.eu/eurostat/databrowser/view/nrg_pc_205/default/table) and [StackPath compilation, Nov. 27, 2026](https://stackpath.ie/us/electricity-prices-for-data-centres).
- **$0.195/kWh:** Ireland large non-household consumer reference, rounded to the nearest half cent from $0.193/kWh in the same Eurostat band and period, as compiled by [StackPath](https://stackpath.ie/us/electricity-prices-for-data-centres). This is a comparatively expensive established data-center market.
- **$0.24/kWh:** California industrial average, rounded from 24.17¢/kWh in September 2026 ([EIA](https://www.eia.gov/electricity/monthly/epm_table_grapher.php?t=table_5_06_a)). The slider ends at $0.25/kWh to allow some headroom. Hawaii is omitted from the reference scale because the emphasis is on established computing markets.

Iran is not assigned a slider marker: a [2019 Congressional Research Service report](https://www.everycrsreport.com/reports/R45863.html) cited subsidized electricity at about $0.006/kWh, but this historical figure is not a large data-center tariff. Iran has different tariffs for cryptocurrency mining, and its exchange-rate and subsidy structure make a comparable current computing-facility rate difficult to establish. No inference is made that low tariffs are available at sustained gigawatt-scale loads.

Currency conversions: Kuwaiti estimates use an approximate exchange rate of $3.25/KWD; Saudi Arabia uses the 3.75 SAR/USD peg. Chinese and Russian references use the [Bank of Russia official exchange rates for December 4, 2026](https://www.cbr.ru/eng/currency_base/daily/?UniDbQuery.Posted=True&UniDbQuery.To=04.12.2026), 82.838 RUB/USD and 12.4213 RUB/CNY (approximately 6.669 CNY/USD). European references use the H1 2026 average of $1.167/EUR reported in the StackPath compilation. All slider markers are rounded to $0.005 increments and are clickable. Rates are indicative, use different consumption bands, tax treatments, time periods and contract structures, and are not comparable binding offers for a 100 MW or larger facility. Electricity prices alone do not establish accelerator availability, intelligence access or state computing capacity.

The slider is independent of the hardware year and represents a constant effective electricity rate over the entire recovery period. It changes cost only, not recovery time or hardware capacity. Prices are modeled in constant 2026 dollars. The $0.01 lower bound is an illustrative scenario rather than a technology-specific forecast.

For facility capacity `P` in MW, elapsed attack time `T` in seconds, selected electricity price `e` in USD/kWh, and `Y = 31,557,600` seconds per year:

- Electricity: `P * 1000 * (T / 3600) * e` dollars.
- All-in (annualized): `P * 5,761,700 * (T / Y) + electricity` dollars.

Non-electricity annualized cost stays fixed when the price slider moves. At $0.05/kWh the original all-in cost is reproduced exactly.

The all-in figure **includes** electricity, rather than adding it again. The two columns are alternative cost measures, not additive. At 100 MW for one year these formulas yield $43.83M electricity and $620M all-in. Annualized cost approximates hardware, replacements, facilities and power; it is not a purchase quote, financing model, depreciation schedule or minimum capital requirement. For short attacks, especially those lasting less than a hardware service life, prorating an annual budget can substantially understate the funds needed to acquire and construct a dedicated facility. For long attacks, the assumption of unchanged hardware and prices is increasingly unrealistic.

The same facility-cost proxy is used for GPU and hypothetical ASIC, and scaled linearly across all capacities and future hardware years. Actual ASIC development, manufacturing, capital costs and power are unknown. Future efficiency increases reduce elapsed time, not the assumed non-electricity annual cost per MW. The selected energy price controls the electricity component. No assumption is made that future procurement prices or real electricity prices actually remain constant. Cost estimates inherit the same uncertainty about computational work units and parallel scaling as the time estimates. At fixed hardware and efficiency, a larger facility reduces time in inverse proportion to its capacity, so modeled total cost is nearly unchanged (except integer device rounding). This is a property of the simplified linear cost model, not a claim about real economies of scale.

## 4. Multiple-key recovery time

This section uses the same unrounded T1 as the chosen hardware in Section 2 and inherits the selected curve, security strength, hardware year and computing capacity. It has one independent control: hardware profile. M is the total number of independent exposed keys on the same mathematical group, including the first. The table shows additional time beyond the first key:

- Independent attacks: `(M-1)*T1`.
- Conditional idealized shared-work attacks: `(sqrt(M)-1)*T1`.
- Total time, including key 1: `M*T1` or approximately `sqrt(M)*T1`, respectively.

M = 10, 99, 9,999, 999,999 and 99,999,999. If T1 is one year, keys 2–99 take 98 additional years independently or approximately 8.95 additional years with idealized shared work.

The square-root relationship is an approximate multi-target discrete logarithm result from [Bernstein and Lange, §§4.2–4.3](https://eprint.iacr.org/2024/1265). It does not make the first recovery easier simply by supplying more keys. It requires a suitable integrated batch attack, shared group, exposed independent keys, storage and coordination. It has **not** been established for either the hypothetical reduced-exponent algorithms or the cubic polynomial model. A polynomial algorithm might have no useful shared work, or a different amortization law entirely. The additional times are differences between approximate expected aggregate workloads, not conditional waiting times after observing a first recovery. Work from an independently executed single-key attack need not be reusable. No precomputation, storage, communication or growing-fleet effects are modeled. No claim is made about the order of individual recoveries or the ability to pool computation across distinct curves.

## Reproducibility and source status

The calculator is a dependency-free HTML/CSS/JavaScript file. Default exponent is exactly 1/3 (85.33 nominal security bits for a 256-bit curve), selected curve secp256k1, 100 MW facility, 2026 hardware year and Section 4 hardware RTX 5090. The timeline slider selects any year from 2026 to 2045. Its annotated milestones, the named security scenarios, and the major numeric security ticks are clickable; each selects the corresponding slider value. The Today marker selects the conventional exponent 0.5, with the SafeCurves baseline cap displayed as 127.8 bits. Future-year selection switches the hardware rows to projected GPU and ASIC; the Section 4 dropdown follows the available profiles. Moving the slider preserves the selected curve and attack model; selecting a curve bar updates Sections 2, 3 and 4. The exponential family is selected by default. Switching to polynomial restores its separate calibration and fixed cubic model; switching back restores the exponential calibration. Section 4 starts expanded. All calculations are local.

The December 2026 advisory and the 2017 quantum circuit bound were rechecked; other research links and benchmark assumptions are collected references, not independently reverified in this review. Numerical research references are illustrative; the cube-root discussion is sourced from public reporting, not a disclosed algorithm. In particular the lower security estimates and hypothetical ASIC are not validated concrete attacks.

## License

This project is licensed under the [MIT License](LICENSE).
