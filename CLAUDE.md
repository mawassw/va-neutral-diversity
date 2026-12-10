# CLAUDE.md — project#3

Theory + comparative-empirical manuscript in evolutionary genetics targeting **GENETICS (GSA)**. It
takes additive genetic variance in relative fitness ($V_A$) measured in wild pedigrees and puts it
through two equilibrium tests: propagated to neutral diversity it is **too small** to explain the
deficit these populations show; set against mutation–selection–drift balance (MSDB) it is **too
large** to be maintained.

Outputs are publication figures, summary CSVs and the manuscript. No build system, no test suite.
History (old framings, dated session logs, superseded numbers) was cut from this file on 2026-10-27
and is recoverable with `git log -p -- CLAUDE.md`. **Do not reconstruct retired framings.**

## Project framing — settled. If a claim is not here, it is not a claim of this paper.

### The claim

> **The additive genetic variance in fitness measured in wild pedigrees is too small to explain the
> neutral diversity these populations are missing, and too large to be maintained at
> mutation–selection–drift balance.**

One measured quantity, two equilibrium tests, opposite verdicts.

**The diversity verdict is expected; the contribution is the size (Fix 1, applied 2026-11-19).** Nobody
expects heritable variance in fitness to explain the deficit (Charlesworth & Jensen 2022 already put
the effect at 16–55% from the mean estimate; demography is the expected cause). The contribution on
that side is the **per-population size** of the effect, and on the maintenance side the share mutation
maintains. Every section states the expectation before the result and reports each result as a share
(the two shares, Numbers in hand); "test" stays as the name of the procedure, the shortfall is never
presented as a discovery.

**Title (changed 2026-11-18, user; applied in `_main.tex` 2026-11-19, inside `\claude{}`):** *Heritable variance in fitness in
wild vertebrates accounts for a small share of their missing neutral diversity and exceeds what recurrent
mutation is estimated to maintain.* The earlier "too large for mutation–selection balance" claimed more
than the joint sensitivity supports (item 12 of Missing / open work).

**Background organisation.** The work is about the **effect** and the **maintenance** of heritable
variation in fitness; the Introduction presents one literature for each. Precedents: effect —
Buffalo & Kern 2024 (humans), Buffalo & Coop 2019/2020 (*Drosophila*); maintenance — Charlesworth
2015 (PNAS 112:1662, *Drosophila*; acknowledge plainly, do not borrow significance; Johnson & Barton
2005 related). **Charlesworth & Jensen 2022** (GBE 14:evac096) already applied $1/(1+4V_A)$ to the
*mean* of Bonnet's estimates (16–55% at unlinked sites; verified 2026-10-28) — credit it in the
Introduction; the per-population tests with measured μ, DFE and π are ours. Their "order of magnitude
above MSB" sentence is about *Drosophila* (Gardner 2005), not Bonnet. Originality: (1) the same tests applied to wild vertebrates with directly measured
total-fitness $V_A$; (2) the analysis centres on how a pedigree snapshot must be scaled,
$c = \bar V_A/\hat V_A$, to fit each model; (3) **sizing what each equilibrium leaves to other processes**
(2026-10-28): MSDB maintains ~1/20 of $\hat V_A$ in the median population, and $V_A$ accounts for ~2× of
230–38,000× deficits — the quantitative version of Charlesworth & Jensen's qualitative "other forms of
selection must contribute" (which they wrote about *Drosophila*). Precedent, not a question we answer. Buffalo 2021 is a locating citation only. Connallon &
Czuppon 2026 (*Evolution* 80:926, verified) makes no quantitative comparison of Bonnet's $V_A$ with
$U_d s$.

**Introduction rules:** before the last paragraph, only published derivations and results (no κ,
$V_{A,\max}$, $s^*$, $c$). Results only in the last paragraph, GENETICS-style. Each background
paragraph ends on the gap it leaves for wild vertebrates. Fisher may be named before the Discussion
(user, 2026-11-18); the theorem is still not a premise of the claim.

### Why it holds together (all three must survive any edit)

1. **Both tests target the same quantity** — long-run equilibrium additive variance in relative
   fitness, $\bar w = 1$. Same currency, same timescale class.
2. **No single bias in the estimate reconciles both.** Inflated $V_A$ shrinks the MSD discrepancy and
   grows the diversity one, and vice versa. The argument protects against **scale errors** in the
   estimate (the standard criticism of pedigree $V_A$); its content is `eq:compat`, which does not
   involve the estimate (it restates, per population, that MSDB variance removes little diversity at
   unlinked sites; Charlesworth 2012). Were $\hat V_A$ inflated by $1/c_\text{MSD}$ (~20× in the median
   population) only that known result would remain. The paper says so once in Theory
   `sec:conditions`, Results `sec:res_rescaling` and Discussion ¶6 (Fix 3, 2026-11-19). **The maintenance verdict alone is firm for ~6 populations, within ~2×
   for the median under the moderate joint scenario** (ζ 8%, 1% tail, 2× inflation; 2026-11-19, Fix 2).
   Never call it robust without naming the scenario; never "cannot be maintained by mutation" unqualified.
3. **The two ends do not meet.** Under the multiplicative bound, a deficit $1/\delta$ needs
   $V_A \ge \ln(1/\delta)/(4\kappa_\text{max})$: ~1.15 for 100×, ~2.3 for 10⁴× under random mating
   (half with a pair bond), **1.1–1.7 for the nine observed deficits**. MSD needs $V_A \lesssim 10^{-2}$.
   At measured values the small-variance form gives $N_e/N$ = 0.22–0.98 (median 0.61; multiplicative 0.53, bound 0.50 — "roughly halves" only with the multiplicative model named); the
   multiplicative model agrees except where $\hat V_A > 0.25$. The first-order inversion's "12–25" /
   "29–6,000" is outside its domain and **must not be quoted**.
   **Present the snapshot problem through $c$** (Fig. 5; `tab:c` cut 2026-12-09, because every
   population sits in one cell). Diversity needs $c \approx 9$ on average (2.4–80, median 14). MSD, evaluated at
   each population's assigned empirical $\bar s$ (`data/dfe_assignment.csv`), needs $c \lesssim 0.024$
   on average (0.0017–0.11): a gap of ~390× on average, 108–1,890× per population. No single $c$
   satisfies both.
   **D2:** $\pi$ reflects a harmonic-mean $N_e$ over ~$4N_e$ generations, so the target is the
   time-averaged $\bar V_A$ over the coalescent window (`eq:harmonic`; $1/N$-weighted if $V_A$ and
   $1/N$ covary). Under the exponential form Jensen makes a fluctuating $V_A$ remove at least as much
   diversity as its mean (Appendices B/C and Supplementary Methods only since 2026-12-09). **Make explicit that the stationarity the diversity side assumes is what
   the MSD side tests.**

**Fisher's theorem is not part of the claim.** FTNS is single-generation and escapable (the
deterioration-of-environment term can absorb the gain); the diversity consequence is not. That
asymmetry is a Discussion interpretive point, never a premise.

### Numbers in hand

**Diversity side.** 19 posterior modes of $V_A$ (`alldistzip`): min 0.0029, Q1 0.0172, median 0.0997,
Q3 0.2484, max 0.4970. Multiplicative exact $N_e/N$ median ~0.53, min 0.021 (Muro blue tit, 47×);
bound min 0.019. Observed deficits for the 9 populations with $\pi$ and Buffalo $N_c$ (6 species; 4
use literature $\pi$, `data/pi_literature.csv`): **230× to 38,000×**. Least $V_A$ needed 1.1–1.7,
above every upper 95% HPD (max 0.70); at the modes the bound falls short by 80× (bighorn) to 31,000×
(great tits, Hoge Veluwe). Per population: `scripts/R/tab_reduction.R` →
`manuscript/tables/tab_reduction.tex`.

**The two shares (Fix 1.7, adopted 2026-11-18; `scripts/R/shares.R` → `data/processed/shares.csv`,
reproduced 2026-11-19; also the last two columns of `tab_reduction`; point convention).** No new
symbols; defined in Theory `sec:conditions` as $c_\text{MSD}$ and $1/c_\text{div}$.
- Share of $\hat V_A$ that mutation maintains, $U_d\bar s/\hat V_A$ (18): median **4.7%** (Q 1.0–9.0%),
  0.17% (Muro blue tits) to 155% (snow voles); ≥100% in 2 (snow voles, red squirrels 122%); meerkats
  49%. Deficit set (9): 0.17–11%, median 1.4%. Words: "about a twentieth".
- Share of the deficit $\hat V_A$ accounts for, log scale, $\ln[1/(N_e/N)_\text{pred}]/\ln(1/\hat\delta)$
  (9): multiplicative model median **6.9%** (Q 4.0–19.5%), 1.1% (great tits, Hoge Veluwe) to 40% (Muro
  blue tits); bound 1.3–41% (median 6.9%; $= 1/c_\text{div}$); small-variance 1.0–15.5% (median 5.6%).
  Words: "about a fifteenth"; Abstract "a median 7% (1–40%)".

**MSD side** (18 populations, autosomal $L_\text{coding}$, $U_d = 4\mu L_\text{coding}$, both μ):
$U_d$ 0.34–1.26 (direct μ). $s^* = V_A/U_d$ median 0.16 (phylo 0.12, point convention as in the text). $P(s^* > \bar s) \ge 0.89$ in
17 of 18 (snow vole 0.72); $s^*/\bar s$ = $\hat V_A/(U_d\bar s)$ median **21** (point convention,
used everywhere in text; 10–590 birds, up to 35 mammals; the posterior-mode-with-$U_d$-draws value 18
is not quoted); exceeds 1 in 16 of 18 (not snow voles 0.65, red squirrels 0.82), between 1 and 3 only in
meerkats (2.0). Quantities derived from $s^*$ itself (range 0.0064–0.64, $2N_es^*$, $U_d/2V_A$ = 3.3
[0.78–78], purging 0.37–0.99) use the Fig. 4 posterior modes (audit 2026-11-02).
Diversity verdict robust to μ CI (min margin 1.66) and to δ×10 (breeders) unlinked (1.17 with both);
with linkage, under the bound, bighorn/song sparrow at δ×10 reach 1.01/1.03 of their upper HPD at point
μ and **pass (0.86/0.96) at the low end of the μ CI** (audit 2026-11-02). $2N_es^*$ = 2,900–320,000 (11 populations): strong-selection limit holds.
**Target size (2026-10-28, `functional_target.R`, Fig. S_noncoding):** annotated target (CDS ∪ UTR ∪ ncRNA
exons) = 0.8–2.0× the doubled exome (median 1.19), so the primary $U_d$ is *not* generous; with ζ = 15% of
unannotated sequence the median $\hat V_A/(U_d\bar s)$ falls 21 → 4 and only meerkats newly drop below 1
(ζ ≈ 3%). Linked $N_e/N$ moves ≤13% (Wytham +40%); every mapped population with a deficit stays ≥50× short.
**Joint sensitivity (2026-11-19, Fix 2, `sens_maintenance_joint.R`, Fig. S_maintenance_joint, Methods
`sec:meth_joint`):** target (primary, or annotation + ζ = 0/3/8/15%) × hidden tail (p = 0–5% of new
mutations at heterozygous $s$ = 0.5, whole target) × inflation $k$ = 1–10 of $\hat V_A$; point convention.
Alone: 15 fail at ζ = 15%, 14 with a 5% tail, 14 at 10×. Moderate (ζ 8%, 1%, 2×): **12 fail** (7 birds,
5 mammals; 7 with $P \ge 0.95$), median ratio 1.9 (share maintained ~54% vs 4.7%). Stronger (ζ 15%, 2%,
3×): **6 fail** (blue tits ×3, hihi Tiritiri, Wytham great tits, hyenas), median 0.63; only Pirio and Muro blue tits keep $P \ge 0.95$ (Fig. 4b). All pass only at
ζ 15%, 5%, 10×; Corsican blue tits last. Birds ($\bar s$ 0.0013–0.0021) hinge on the tail (1% tail
raises $\bar s$ 3–5×); mammals other than hyenas fail 9–22× at baseline (meerkats 2.0×), 2–5× at ζ 8%
(meerkats pass), so they hinge on target and estimate. Median share maintained at ζ = 15% ≈ a quarter.

**Linked (assigned DFE, `linked.R`; global factor = multiplicative bound in every figure since
2026-11-02, user):** total $N_e/N$ at the mode, $\overline\Omega\,e^{-4\kappa_\text{max}\hat V_A}$ —
great tits 0.016 (Wytham), 0.43 (NL); song sparrow 0.066; collared flycatcher 0.66; mammals 0.15–0.44.
Shortfall at the mode 53× (bighorn) to 15,000× (NL); with the small-variance global factor 75–15,000×
(quoted once in Results). Every population falls short of its observed δ across its whole HPD. At $c = c_\text{MSD}$ linkage barely changes the prediction
(deficit ratio 4,240 vs 4,430). The linked term is a **hybrid**: kernel, $Z_k$, $\nu_k$ presuppose
MSD; the amount of variance is the **measured** $\hat V_A$ ($v_i = \hat V_A f_i$).

**Units.** Bonnet et al. 2022 fitted a zero-inflated over-dispersed Poisson animal model and
back-transformed with $V_A(w) = \mathbf d^\top\mathbf G\mathbf d$, so the estimate is observed-scale,
mean-standardised additive variance in relative fitness — exactly SC's $C^2$ (random mating) and
Appendix A's currency. **Nothing to rescale.** Under a log link $\hat V_A = \mathrm{Var}(z)$ exactly
(de Villemereuil 2016 Eqs 15–16: the average derivative is the mean); $e^{\sigma^2}-1$ is the total
genotypic variance (their Eq. 28), not the additive one; the zero-inflation component makes the
equality approximate (Fix 6, 2026-11-19).

### Scope conditions — state in the manuscript at the point of use

1. $N_e/N = 1/(1+Q^2V_A)$ needs **fixed additive effects**, and then only $\bar V_A$ enters. Breaks
   when an allele's effect depends on its own frequency (underdominance, stabilizing selection).
2. **Bonnet's $V_A(w)$ is single-generation and environment-conditional by construction** ($\mathbf d$
   evaluated at the observed state). The mismatch is visible in the estimator's definition — not a
   criticism of Bonnet et al.
3. **Two persistence windows.** $Q = 2$ needs the sign of advantage to persist ~2 generations (holds
   under MSD, sweeps, fluctuating selection); $\pi$ needs ~$4N_e$. SC's formula gives the *size* only
   under steady retention and **Barton's condition** (allele frequencies change little while an
   association persists; Barton 2000, `11127900.pdf`). That is not stationarity of $V_A$; the
   infinitesimal model meets it for any selection. MSDB uniquely adds a $V_A$ constant over the
   window. Fluctuating balanced polymorphisms may reduce diversity beyond inherited variance —
   **the one open route by which the diversity verdict could be too generous**, stated as an open
   question in the Discussion.
4. **Census timescale mismatch** (MWPG 2026): $\pi/4\mu$ is long-run, census $N$ is contemporary.
   Record the instrument per population.
5. **Non-equilibrium populations are excluded, not explained.** δ ≥ 1 is a failed model check.
   Report the trichotomy (uninformative / violation / consistent) and how many fell out.
6. **Stage of life.** Zero LBS is 53% (baboons) to 96% (Muro blue tits) of records. $N$, $Q$, $Z$
   refer to breeders. Heritable pre-breeding survival is **flagged, not analysed** (its $Q \approx 1$,
   so the mapping overstates it unless survival and fecundity are negatively correlated).

**Bias directions (Methods table).**

| effect | on $\pi_\text{obs}$ | on δ | apparent diversity gap |
|---|---|---|---|
| $N_{eC}$ > contemporary $N$ (bottleneck, fragmentation) | ↑ | ↑ | narrows |
| cryptic immigration | ↑ | ↑ | narrows |
| census timescale mismatch | — | ∓ | either way; state instrument |
| total $N_c$ instead of breeders (×2–10) | — | ↓ | widens |
| Buffalo bird $N_c$ (length-predicted mass, ~1.2 orders low) | — | ↑ | narrows |
| BGS at "neutral" sites | ↓ | ↓ | widens |
| μ misestimated | — | ∓ | does not close the gap |

### Notation — use without exception; one symbol, one meaning; never import another paper's notation

| symbol | meaning |
|---|---|
| $N$ | breeding adults (Robertson / SC's $N$) |
| $N_c$ | total census (Buffalo 2021) |
| $\pi$, $\mu$ | neutral autosomal diversity; per-site per-generation mutation rate |
| $N_{eV}$, $N_{eC}$ | variance effective size; coalescent effective size, $\pi = 4N_{eC}\mu$ |
| δ, $\hat\delta$ | δ = $\pi/(4\mu N) \approx N_{eC}/N$, a parameter ($N$ = harmonic-mean breeders over the genealogy); $\hat\delta = \pi_\text{obs}/(4\mu N_c)$, its estimate (2026-11-18). Observed values, table column, Fig 3 points and Fig 5 y-axis are $\hat\delta$; curves over δ stay δ |
| $V_A$ | additive variance in relative fitness, $\bar w = 1$; written $V_A(w)$ once where each section defines it, $V_A$ after (author's intro, 2026-11-12) |
| κ, κ(α), $\kappa_\text{max}$ | mating-system scalar: 1 random mating; $\kappa_B = 2 - \tfrac32\alpha + \tfrac58\alpha^2$ under social monogamy; $\kappa_\text{max}$ = 2 with pair bond, 1 without (Weissman & Barton 2012) |
| $V_{A,\max}$ | small-variance ceiling $(1-\delta)/(4\kappa\delta)$ (Appendix B.2) |
| $V_{A,\delta}$ | $\ln(1/\delta)/(4\kappa_\text{max})$, least variance that could explain δ |
| $Z$, $Z_k$ | retention (SC 1995's $G$, named once as theirs); $Z_k = 1 - s_k$ per class |
| $Q$ | unlinked transmission factor $2/[2 - Z(1+r_{mf})]$, = 2 at $Z = 1$ |
| $z$, $a$ | breeding value for log-fitness ($w \propto e^z$); $a = z - \bar z$ to first order |
| $R(z)$ | expected long-term contribution, $\exp[2(z-\bar z) - 2V_A]$ |
| $A_X$, $h_t$, $x_i$ | Appendix C/B quantities (first-order cumulative advantage, carriers' breeding value, neutral frequency) |
| $\rho = (1-r)Z$ | linked persistence; kernel $1/(1-\rho)$ |
| $M$, $M_i$; $r$; $r_{mf}$ | map length (Morgans) only; recombination fraction only; mates' correlation (0 in primary) |
| $\overline{Q^2}_i$, $\overline{Q^2}(y)$ | position-averaged $Q^2$ on chromosome $i$ (not "interference", which reads as crossover interference); profile at $y$ (bare $Q^2$ = unlinked constant) |
| $s, s_k, \bar s, s^*$; $\varphi_k$; $\nu_k$; $\zeta$ | heterozygous effect; DFE class fractions; class share of $V_A$, $\varphi_ks_k/\bar s$; unannotated sequence counted as target (Fig. S_noncoding) |
| $m'$, $f'$ | social partner (Appendix C) |
| Γ, η, ε; Λ; Ψ, χ, ξ, $\beta$, $\bar\beta$, $\beta_X$, $\tilde\beta$; $n_i$ | Appendix D.2 constants; D.5 exponents; Appendix C coefficients; D.6 element count |
| $C^2$ | SC's family-fitness variance: $V_A$ random mating, $2V_A$ with a pair bond |

Retired: $Q_u$, $Q(s)$, $t$, $s_\text{het}$, $\overline{Q^2}_\text{linked}$, $\kappa_\text{mult}$ /
κ(0) (now $\kappa_\text{max}$), Woolliams/B&E symbols. No symbol for LD ($D$ unused).

**Which $N_e$ (2026-11-18, user).** The predicted $N_e$ is the inbreeding = coalescent size (Appendix B,
`eq:B_dF`); the variance size converges to it only when $N$ and $V_A$ are constant. The sizes coincide in any
constant-size, constant-reproduction population (not only Wright–Fisher; Caballero 1994) and part when $N$
changes (Crow & Denniston 1988). Never call our $N_e$ "the asymptotic variance effective size". The diversity
verdict reverses only if $N_c$ overstates the harmonic-mean breeders by at least the shortfall (80–31,000×
unlinked bound; 53–15,000× linked), stated in Supplementary Results: diversity/linkage (main text since
2026-12-09: shares and $V_{A,\delta}$ only). Under the multiplicative bound a fluctuating $V_A$
removes more diversity than its mean (convexity), so $V_{A,\delta}$ constrains $(4\kappa_\text{max})^{-1}\ln
\overline{e^{4\kappa_\text{max}V_A(t)}}$, not $\bar V_A$; stated in Appendix B (`app:B_first`), Appendix C
(`app:C_required`) and as an opposite-direction factor in Supplementary Methods (`supp/supp_methods.tex`);
not in Theory since 2026-12-09.
**Finite-population limit of the bound (2026-11-18, user asked to develop):** a population of $N$ realizes
$e^{-4\kappa_\text{max}V_A}$ only while $8\kappa_\text{max}V_A \lesssim \ln N$ (ancestors $4\sqrt{\kappa_\text{max}V_A}$
SD out, fraction $e^{-8\kappa_\text{max}V_A}$), i.e. down to $N_e \approx \sqrt N$; beyond it coalescence comes in
bursts (multiple mergers). Required $V_{A,\delta}$ = 70–95% (median 88%) of that limit with $N_c$, 48–83% with
$N_c/10$. Since 2026-12-10 (user): Supplementary Results: diversity (70–95%) plus Appendix B
`app:B_tail` + simulation (`scripts/R/check_tail_realization.R`), which keeps the multiple-merger citations
(Eldon & Wakeley 2006, Diamantidis et al. 2024, Neher & Hallatschek 2013); out of Theory and the Discussion.
No new symbol for the limit. $c$ covers spatial as well as temporal unrepresentativeness.
Why not PSMC/SMC++: every genomic $N_e$ already contains $V_A$-driven drift, none gives long-term $N$ (Methods).
**Blue tits (checked 2026-11-18):** Rouvière is *deciduous* mainland, Pirio *evergreen* Corsica; the
Dias & Blondel source–sink maladaptation story concerns mainland evergreen patches and is not tested by
Charmantier et al. 2016 (Evol Appl 9:135), which is cited only for divergence over km despite gene flow;
Perrier et al. 2020 (Evol Appl 13:1145, read 2026-11-18) does not test it either; it infers strong,
long-lasting gene flow between neighboring deciduous/evergreen populations (F_ST 0.003) despite strong
phenotypic divergence, and Corsica–mainland isolation for ~4,500 generations; cited with the review. Migration–selection balance (Lenormand 2002) is a named
maintenance route in Discussion ¶5.

**Review highlighting (2026-11-18, user; replaces the short-lived `\edit`/`\cut`, which broke Overleaf).**
New or changed text is wrapped in `\claude{...}` exactly as in rmt-pca (faint-blue soul `\hl`, plain
`\newcommand`, no `\soulregister`). `\cite`, `\ref`, `\eqref`, `\autoref` and `\texttt` stay **outside**
the span: close it before the command and reopen after (`\claude{… (Figure}~\ref{fig:x}\claude{a).}`).
One span never crosses a paragraph break; no `\ ` control space inside (use `~`). **Cuts are made
outright, not flagged.** Strip all highlights by redefining `\claude` to `#1`.
**Redundancy pass (2026-11-18, user):** a claim, assumption or condition is stated once at its home
(Theory for conditions, Results for numbers) and referenced elsewhere; Results carry no sentence that
restates the heading or the previous sentence. Pre-breeding survival ($Q = 1$) is now a `sec:approx`
item (Methods already pointed there).

**The three forms are nested, not competing (2026-11-18, user).** Small-variance approximation = the
small-$V_A$ limit of every smooth fitness map, including the multiplicative one; multiplicative model =
exact for the map the animal model assumes when it estimates $\hat V_A$ ("the prediction consistent with
how the estimates were made", never "primary"); bound = the largest reduction the multiplicative model
allows. Their difference measures dependence on how loci combine (> ¼ only where $\hat V_A > 0.25$, 5 of
19). Stated in Theory `sec:onemodel`; same order and wording in Results, Methods `sec:meth_mating`,
Fig. 1 (multiplicative model gray-filled circle with HPD, limit open, bound cross; panel b bound solid, limit dashed)
and `tab_reduction` (model, bound, approx.). **Mechanism reminders (user, 2026-11-23):** Results name a
mechanism in one clause or sentence, with a pointer to its Theory home (`\autoref`/`\eqref`), and do not
re-explain it; naming the cause is not redundancy, re-deriving or re-justifying it is. Exemplar: "The
multiplicative model predicts a larger reduction because, with expected fitness exponential in the breeding
value, the variance of long-term contributions grows as $e^{4V_A}-1$ under random mating rather than as
$4V_A$ (`sec:onemodel`)." No "Recall that". **General finding first (user, 2026-11-23):** a
Results sentence leads with what holds for most populations and then gives the exceptions with their size;
never open on the exception and leave the general case to a closing "so in the other N" clause. Every
relative quantity names its reference ("within a quarter of the small-variance approximation"), and
"does not depend" is reserved for no difference ("depends little" otherwise). **Corsican blue tits** (Methods `sec:pi_methods`): species-level
π and $N_c$ fit Pirio/Muro less closely than Rouvière (isolation ~4,500 generations, island $N_e$ 7.5×
smaller, ~4% chance of in-island coalescence since; Perrier et al. 2020).

**MSDB vs MSB (2026-11-09).** The equilibrium tested is named mutation--selection--drift balance
everywhere (claim, headings, verdicts): drift never adds variance, so $U_d\bar s$ bounds it at any $N_e$
and the verdict is stronger with drift in. Theory `sec:msdb` states once that the strong-selection
limit reduces MSDB to mutation--selection balance; "mutation--selection balance" only for genuinely
no-drift statements ($q \approx \mu/s$ in Appendices B/A; Connallon & Czuppon's loci in Discussion ¶5).
The Abstract's maintenance and rescaling sentences say "mutation--selection balance" (author, Overleaf 2026-11-09; kept in the Fix 1.8 abstract, 2026-11-19), an exception to this rule.

**Selection regimes have three named axes.** "Strong/weak" = against drift only ($4N_es$). Purging
rate $s$ = "fast/slow purging". $V_A$ vs 1 = "small variance" / multiplicative. Never a bare
"strong/weak" for the other two.

**Ancestor-centered vs gene-centered perspectives** (American spelling; "perspectives", never
"readings") — point out where it helps.
Ancestor: $R(z)$ and drift from its variance (Robertson; Wray & Thompson 1990). Gene: a neutral
copy's association with its background summed over generations ($Q$). Barton & Etheridge 2011 is the
bridge citation. They coincide at unlinked sites (why the global $N_e$ is global) and part under
linkage, the homologous haplotype, and the social partner. Consequence: a pedigree supplies all the
global reduction needs; the local reduction needs segment inputs ($f_i$, $Z_k$), which is why MSDB is
required only there.

**Long-term contribution as the shared basis (2026-10-29).** Robertson/SC 1995, Woolliams et al.
1999 and B&E 2011/W&B 2012 all compute $R$; at unlinked sites $N_e/N = \mathbb E[R]^2/\mathbb E[R^2]$
(`eq:ratio`, displayed in Theory `sec:unlinked`; derived from the coalescence sum in Appendix B as
`eq:B_ratio`, which is $N_{eC}$, not single-generation $N_{eV}$). They differ only in $R$'s dependence on
breeding values: linear with slope $Q$, $Z$ a parameter (SC → $Q$, $Z_k$); linear regression on
several advantages (Woolliams → κ(α), own/partner/cis); exponential, $Z = 1$ exactly (B&E →
multiplicative model, bound, $\kappa_\text{max}$). State each model's role where it is used; Table
`tab:models` (Theory, end of `sec:onemodel`) maps them. κ = variance of $R$ averaged over sexes in
units of $4V_A$; $\kappa_\text{max}$ the same for $\log R$. $\hat V_A$ = variance of $R$'s first
factor (own expected relative breeding success); $Q = 2$ = descendants add as much again. **Shared
assumption** = same selection over the few generations a contribution spans (SC's steady retention,
general form), **not** constancy of $V_A$ over the coalescent window. **Exact only at unlinked sites**;
at linked sites the segment's contribution sets drift.

### Wording conventions — every section, figure, caption

- **$N_e/N$, never $N/N_e$**; bounds as "$N_e/N$ is at least 0.22". R columns `reduction_*` are
  $N/N_e$ — convert before quoting. Every "$N_e/N$" says which: **demographic** $N_{eV}/N$ (0.1–0.5)
  or **diversity** $(\pi/4\mu)/N_c$ ($10^{-2}$–$10^{-5}$; δ is this one).
- **"Test", never "comparison"**; passed where its ratio ≤ 1.
- **"Random mating"** (κ = 1) vs "social monogamy" / "strict monogamy" (α = 0). Pairing at random
  w.r.t. breeding value ($r_{mf} = 0$) keeps its own wording.
- Three forms: **small-variance approximation** $1/(1+4\kappa V_A)$; **multiplicative model** (exact
  under $w \propto e^z$); **multiplicative bound** $e^{-4\kappa_\text{max}V_A}$. Never "first order",
  "all orders", "upper bound on the reduction" in prose/captions/labels; in appendix derivations,
  "for small $V_A$".
- No "enter(s)" / "fall(s)". No constraint jargon ("does not bind").
- Cut sentences that only restate Methods or Theory.
- **Discussion: no figure citations.** Work as agent ("I"; single author, no "we/our" anywhere since 2026-12-10) at paragraph openings; mechanism
  in main clause, consequence in a so/which/because clause; **no mirrored sentence pairs**; no
  signpost/enumeration sentences; close paragraphs on an implication; at most one short punch
  sentence every two or three paragraphs.
- **Two levels of selection.** "Directional" only for phenotypes. Alleles: "purifying" / "positive".
  Never "directional sweeps". At MSDB, $U_d\bar s$ is the variance, the per-generation gain, and the
  mutational loss that cancels it.
- No footnote distinguishing our κ from Buffalo & Kern's.
- **LD:** the neutral–selected association is linkage disequilibrium, defined in Introduction ¶3
  (Barton 2000; applies to unlinked sites too) and Theory `sec:unlinked`. Use "LD" where its decay is
  the point; elsewhere "association".
- **No "clause: clause" colons** (semicolons fine). Colons for displayed equations, definitions,
  lists stay. Merge through syntax, not colons.
- Small-variance ceiling range: "a population that retains at least $1/(1+4\kappa)$ of its neutral
  expectation, about a fifth under random mating and a ninth under strict monogamy".
- Report the per-population test in π units ($\pi_\text{pred} = 4\mu N(N_e/N)_\text{pred}$ vs
  $\pi_\text{obs}$); δ stays as the x-axis of the ceiling curve.
- **Default to merging and compacting sentences rather than asking**; ask only about real content cuts.
- **Discussion vs Results (2026-10-27):** every number first appears in Results (or Theory, if
  derived); Results carry no literature-interpretive or summary sentences. Discussion order is fixed
  in the header comment of `discussion.tex`; each cited work in one paragraph; no figure or table
  citations; ~1,800 words (exemplar 1,184, wider audience).
- **Headings (2026-10-27):** sentence case everywhere, appendices included. Say "at unlinked / linked
  sites" in headings. **"Global / local" effective size or reduction is retired as a named term in every
  section (user, 2026-11-23):** say "the reduction at unlinked / linked sites", "the unlinked factor"
  and "the linked term" (`total_red` underbraces); Theory `sec:unlinked` keeps the idea, unnamed, that the
  unlinked reduction reaches every site and linkage adds to it. Ω is "the
  linked factor", never "penalty". "Long-term", never "long-run". Results headings are declarative
  findings; Methods names each test it runs ("Maintenance test", "… and the diversity test").
- **Diction (author's Overleaf pass, adopted 2026-10-27).** No "read" for "interpret" (or "read the
  other way"/"read forward"); no "run(s)" for ranges ("ranges from") or directions; name the noun
  rather than a distant "one"; "a single" for the determiner "one"; "requires" not "needs";
  "offset" not "cancel"; "amplifies" for linkage's effect (not "deepens"/"exacerbates"); "resolve"
  not "close" a gap; "predicted" wherever a model output could be read as observed. Results and
  Theory use $\hat V_A$ / $\bar V_A$ / $Z$ for the quantities; Discussion and Abstract keep words.
  The verdict wording is "too small" (never "too restricted"). Comma after an introductory phrase
  that precedes math.
- **Sentence architecture (author's intro pass, 2026-11-12; propagated to all sections):** split
  "X, and Y, so Z" chains; front causes ("Because X, Y") or open the consequence sentence with an
  explicit connective ("However,", "Consequently,", "Yet,", "Similarly,"), overriding the earlier
  no-sentence-initial-"However" item; name the referent instead of "it"/"this"; plain, precise verbs.
  **Not** carried outside the intro: intensifiers ("fundamentally", "drastically", "strictly", "vastly")
  and new em-dashes (user, 2026-11-12). The Discussion keeps its closing *so* clauses.
- **"Biased toward passing"** is the one phrase for approximations chosen to favor a test (not
  "optimistic", "most favourable to explaining").
- **Threshold analysis / compatibility test (user, 2026-11-23).** Computing $c_\text{MSD}$ and
  $c_\text{div}$ per population is the **threshold analysis** (each is a **threshold** on $c$); the
  condition $c_\text{div} \le c_\text{MSD}$ (`eq:compat`) is the **compatibility test**, failed by
  every population in the deficit set. Defined in Theory `sec:conditions`; Methods
  `sec:rescaling_methods` is titled "Threshold analysis and compatibility test"; Results
  `sec:res_rescaling`, Fig. 5 caption and Discussion ¶6 (defined in words) and ¶8 use the same terms.
  Not "sensitivity analysis" (taken by the joint, target and gene-count analyses), not "feasibility",
  no econometrics terms ("partial identification"). Only the threshold analysis uses $\hat V_A$.
- **One intuition per quantity (Fix 9, 2026-11-19):** each formally defined quantity is given one
  intuitive sentence at its definition; results elsewhere relate to it in one sentence, without
  re-explaining; the Discussion pairs each formal lesson (in words) with its comparative finding.
  Homes: $V_A$ scale and δ/"deficit" ($1/\hat\delta$) in `sec:quantity`; $U_d$, $U_d\bar s$ after
  `eq:strong`; $R$ and `eq:ratio` in `sec:unlinked`; $Z = 1$ at `eq:Q`; κ's two ends after
  `eq:kappaB`; $1/(1-\rho)$ in Appendix D, $\overline{Q^2}_i$, $\Omega_i$ and $\overline\Omega$ in Methods
  `sec:linked_methods` (since 2026-12-10; Theory `sec:linkage` states the mechanism in words only).
- **The wording must not stand between the reader and the claim (author, 2026-11-02).** Five checks,
  applied to the whole Discussion on 2026-11-02: (1) **no label for content**, so state a model's
  conditions, not its name, and no symbols or acronym-terms ($c$, δ, $U_d$, "global/local reduction",
  "coalescent window", "strong-selection regime", "Santiago–Caballero prediction") in Discussion
  prose; (2) **no figurative verbs** that hide the claim ("locate", "place against", "absorb",
  "capture", "bear on", "point to", "integrate", "leave traces"); (3) **an abstraction does not act**,
  so "our test shows that …", never "the test leaves / extends / brings / asks"; (4) **evidence
  before the general claim**, with the claim in a closing *so* clause; (5) **anchor a result to the
  matching published one where it is stated**, and cut clauses that add nothing. Applied to Abstract,
  Introduction, Theory, Methods and Results on 2026-11-02 too (there, check 1 only for terms used
  before definition or names standing in for needed conditions; symbols stay). Kept at the author's
  request: Discussion ¶1 "both equilibria leave most of what they are meant to explain"; author's
  Overleaf "Compared against" in Discussion ¶1 left as written.
- **Discussion compacted 2026-11-02 (author-approved):** 12 paragraphs → 8 (~1,950 words), each
  built on one open question in the field: summary → missing diversity (demography) →
  genome-wide vs along-chromosome effects → maintenance and the deleterious mutation rate → what
  maintains the rest + Fisher → no single bias reconciles both (spine, narrowest margins) →
  Barton's condition / balancing selection (open question) → future estimates (closes ¶1's
  question). The list of approximations, bias numbers and right-skew/clustering departures live in
  Theory `sec:approx`/Results/Methods only; pre-breeding survival moved to Methods (pedigree
  estimates subsection).
- **Discussion and Abstract state a model's conditions, not its name (2026-11-02).** Not "under the
  multiplicative model" but "if the effects of loci on fitness multiply and breeding values for
  log-fitness are normally distributed (as the animal model assumes)"; the bound adds "nothing limits
  the fitness of the most favored lineages and socially monogamous partners share all their
  offspring"; the small-variance approximation is "an approximation that holds while the variance is
  small". Theory/Results/Methods keep the names.
- Charlesworth & Jensen 2022 is cited in one Discussion paragraph (¶2, missing diversity), both for
  the 16–55% from the mean estimate and for the demographic account (consolidated 2026-11-02). Accepted
  exception (Fix 1.4, 2026-11-19): Results `sec:res_unlinked` also cites it, anchoring the median 47%
  reduction; the Introduction (¶6) credits it as before.
- **Captions:** bold first sentence stating the figure's claim (supersedes the 2026-10-23
  "descriptive caption" choice), then description; no formulas, equation refs or citations beyond
  what defines a plotted quantity. Fig. 3 / Fig. S4 linkage color is "teal" (`#01665E`, as drawn; author 2026-10-29).
- **rmt-pca voice items adopted 2026-10-27:** a question opener at most once in Results
  (`sec:res_deficit`); graded plausibility diction ("large but not inconceivable"); an
  "Intuitively," sentence after a formal result; derived (not data) worked numbers allowed in
  Theory; underbraced factor names in `total_red`; first person "I" only (single author); one
  forward bridge at the hinge between the two tests (end of `sec:res_linked` since Fix 5). Not imported:
  sentence-initial "Thus/However", "i.e./e.g.", formulas in captions.

### Supporting results — real, not the identity (never in title or abstract's first paragraph)

- **$V_{A,\max}(\delta)$ / $V_{A,\delta}$ curves** — reusable; publish as curves. $V_{A,\delta}$ is
  main-text Fig. `fig:ceiling` (`sec:res_deficit`). **$V_{A,\max}$ is supplementary since 2026-11-19
  (Fix 5):** note at the end of Appendix B `app:B_first`, Fig. `fig:S_ceiling`, one pointer clause in
  Theory `sec:conditions`. Not currently exceeded: 0 of 19 at δ ≤ 0.2, 2 at 0.25–0.3, 5 at 0.5, 15 at
  0.9; every $\hat\delta$ is 2–4.5 orders below where its estimate would reach it.
- **$\overline{Q^2}$ along a Haldane map** — closed form (dilogarithm). Method, not finding.
- **κ(α)** — makes $N_e/N$ consistent with Bonnet's single $V_A$ across sexes and mating systems.
  Built on Woolliams, Bijma & Villanueva 1999 and SC 1995. Supplementary.
- **DFE on the MSD side** — strong-selection $V_A = U_d\bar s$ whatever the shape, so $s^*$ estimates
  the arithmetic mean; leptokurtosis lowers sustainable $V_A$ only via nearly neutral classes. Not
  "large-effect alleles dominate $V_A$".
- **Independence of inputs from diversity data** — short Methods subsection; not a gap being filled.

**Novelty ledger (keep derivations only for these):** EPP bracket at all orders (Appendix C.4);
κ(α) Models A/B and the own/partner/cis split; Haldane position averaging, linear lower bound,
Ω ≤ 1, spatial result (Appendix D); `eq:compat` and the $c$ framework. Everything else is cited
(Robertson; SC 1995/1998; B&E 2011; W&B 2012; Wray & Thompson 1990; de Villemereuil 2016; Appendix A
sources).

### Retired claims — do not let these come back

| retired claim | why dead |
|---|---|
| "The two routes fail in opposite directions" (vs Buffalo 2021) | borrowed significance |
| "Prediction overshoots diversity by 2–3 orders" | model removes at most ~20× |
| "Published pedigree estimates exceed $V_{A,\max}$" | 0 of 19 at δ ≤ 0.3 |
| "The bound binds only the directional component" | fluctuating selection still erodes diversity |
| Circularity of diversity-calibrated estimates as the motivation | Methods strength only |
| Lewontin's paradox as thesis; Buffalo 2021 as foil | locating citations only |
| Balancing/fluctuating selection as an escape from the diversity ceiling | MSD side only |
| Opportunity for selection $I$, any $V_A \le I$ argument | struck by user |
| FTNS co-requiring the long-run quantity | FTNS is single-generation |
| "$N_e/N \ge 1/2$" ($G = 1 - V_A$) | additive-map artifact; Appendix B.4 remark only |
| "$V_{A,\max}$ = 29–6,000" / "needs $V_A \gtrsim 12$" | first-order inversion outside domain |

**Recurring failure mode:** borrowed significance — positioning the work as the answer to someone
else's open challenge (Buffalo, Lewontin, Charlesworth/Connallon & Czuppon). **Standing test:** remove
Buffalo 2021, Lewontin-as-thesis, Charlesworth 2026 — still interesting? If not, it is decoration.
Connallon & Czuppon and Charlesworth 2026 explain *how* large $V_A$ is maintained; this paper takes
$V_A$ as input. Not competitors.

### Data decisions

- **κ:** Model B primary, Model A sensitivity; κ = 1 for non-monogamous systems; κ_B 1.32–1.86 for
  socially monogamous populations. EPP rates and sources in **`data/epp_sources.csv`** (BTP 0.25 and
  BTM 0.18 per-site assignment unconfirmed; needs Charmantier et al. 2004).
- **μ:** both `mu_phylo` (Wang & Obbard 2023) and `mu_direct` (Lewin & Eyre-Walker 2026) carried, not
  averaged.
- **$U_d$ autosomal only.**
- **$N_c$:** Buffalo 2021 published values, own species only (10 of 19); no reimplementation, no
  breeder-fraction $N$ for the preprint. State the bird-density caveat and that his *Ovis aries* is
  domestic sheep.
- **DFE: one per population on both sides** (`dfe_assigned()` in `linked.R`,
  `data/dfe_assignment.csv`): collared flycatcher own; other passerines pied + collared flycatcher
  ($\bar s$ = 0.0013); bighorn, Soay, red deer, hyena, meerkat vaquita + fin whale (0.0195); macaque,
  baboon human (0.0139); rodents house mouse. Lin et al. 2026 $|s|$ is heterozygous.
- Linkage maps (sources in `supp/supp_tables.tex`, `tab:S_sources`, Table S3): sex-averaged **except** rhesus macaque
  (Versoza 2024, male-only, captive Indian-origin) and baboon (*P. hamadryas* colony, sex-averaging
  unconfirmed). Coding-bp $f_i$ is primary, gene count supplementary. π is a species-level
  approximation to neutral diversity (Lewin & Eyre-Walker means mix 4-fold, synonymous, all sites).
- **Analysis sets:** 19 for $V_A$-only/unlinked; "deficit set" (9, with π and $N_c$); "mapped set"
  for linked. Say which set each result uses.

### Missing / open work

1. **$\pi_\text{obs}$ and census $N$** for more populations — the only blocking unknown.
2. Re-voicing of all sections by the author (Introduction, Theory, Results, Discussion and Abstract
   are drafted scaffolding).
3. Methods reviewer pass.
3a. **Compaction pass (2026-11-09, author-approved):** abstract 249 words (limit 250; replaced 2026-11-19 by the Fix 1.8 draft, 250 words); Introduction
   ~1,610, Theory ~4,800, Methods ~2,915, Results text+captions ~3,185, Discussion ~1,944. After Fix 4
   (2026-11-19, `wc -w` of the whole file, comments included / excluded): Theory 5,723 / 5,210 (was
   6,563 / 6,091; review target ~3,500), Results 3,262 / 3,046, Introduction 1,821 / 1,586, Abstract
   319 / 281, Methods 4,212 / 3,963; Discussion unchanged (target
   ~1,800; optional cut D2, ¶5's closing "predict different patterns" sentence, kept). Extra-pair
   paternity sources and map citations now live in `tab:S_sources` (Table S3, α column); Methods has the
   bias-direction table `tab:bias`. Bonnet et al. cited in Discussion ¶1 and ¶5, an accepted
   exception to the one-paragraph rule. Open: Results `% AUTHOR` question paragraph in `sec:res_deficit` still to keep, re-voice or cut.
4. **Citations (2026-10-27):** every citation is `\cite{}` (biblatex `numeric-comp`, `sorting=none`,
   10 names before "et al."); `references.bib` holds all 92 cited works, Crossref-checked. Keys are
   first author + year (`buffaloKern2024`, `wangobbard2023`); new citations follow the same scheme.
   Narrative citations keep the names ("Charlesworth~\cite{...}"). Still to confirm: identity of
   Barton 1998 (hitchhiking genealogies; not yet read), Mawass & Milot 2025 (taken as the JEB
   pedigree-attributes paper), Engen et al. 2005 (the *Genetics* age-structure paper). Resolved
   2026-10-29: Kimura 1969 and all pinpoint equation citations (author); Henderson 1975 pp. 423–447;
   Crow 1958 has a JSTOR URL (pre-DOI); Lewontin 1974 is the book (no DOI — 10.1093/ije/dyl062 is a
   different 1974 Lewontin paper).
5. **SLiM test** (once installed): additive vs multiplicative maps at $V_A$ = 0.01–1.5, measuring
   $N_e$ directly, fitness truncation; monogamy + EPP under Models A and B.
6. ~~Supplementary figures not restyled~~ Closed 2026-11-30: `figS_gap.R` and `figS_rescaling_linked.R` use
   `theme_genetics()`; S_gap rows via `pop_label()`; S_rescaling_linked legend in Figure 5's wording (long-term,
   multiplicative bound, MSDB), caption "Teal" for the linked curve. Numbers unchanged.
7. Author's own clause-colons in Theory not yet removed.
8. **Provenance decisions for the author (2026-10-28, marked `% TODO(author)` in Methods/`tab:S_sources`):**
   hihi chromosome-level assembly (author has requested access, 2026-10-28; NCBI has scaffold only).
   EPP all confirmed: Rouvière 0.14 and Pirio 0.25 (Charmantier & Blondel 2003), Muro 0.18 (Charmantier
   et al. 2004, author 2026-10-29), flycatcher 0.15 (Sheldon & Ellegren 1999: 71/459 = 15.5%, 1994).
   Snow vole $\mu_\text{direct}$ switched 2026-10-29 to Lewin STable1 *Mus* 5.08e-9 [4.73, 5.56]e-9 (was
   5.35e-9 with an unsourced CI); Fig. 4, S_gap, S_noncoding regenerated.
   Resolved 2026-10-28: `alldistzip` = MCMC draws supplied by T. Bonnet (Data S1 holds only phenotypes
   and Ainv); LG↔chromosome by name, microchromosomes by physical-length/map-length agreement; baboon
   map Rogers 2000 except chr 5, 12, 18 (Cox 2006); gene counts → protein-coding only. 2026-10-29:
   $\mu_\text{phylo}$ = Wang & Obbard predictions for the $\mu_\text{direct}$ species (hyena *Panthera
   pardus*; meerkats *Felis catus*); Soay/bighorn keep *Cervus nippon* (author; *Bos* direct rate is a
   CI-less preprint; *Capra* alternative recorded in Methods comment). All pinpoint equation/section
   citations checked by the author against the sources (SC95 Eq 16, SC98 Eq 8, Charlesworth 2012 App.,
   de Villemereuil 2016 Eqs 15-16, B&K24 S-Eqs 28-29/32/33, B&E 2011 App. B, Woolliams 1999 Eq 6b,
   Kimura 1969); Appendix A.1 now writes E[H] in 4N_es (no β, which Methods uses for the gamma scale).
9. **Staleness found 2026-10-28 (not fixed):** `data/README.md` κ range (1.22–1.93, now
   1.32–1.86); `data/processed/parameters.csv` unused; `genomic_parameters_summary.csv` blue-tit row is an
   old assembly; `load_chromosomes()` defaults and `fig2_linked.R` l.238 comment stale. Bighorn `Physical_Length_bp` in
   `chromosomes.csv` is the last annotated coordinate (≤205 kb short; negligible). Red squirrel assembly
   GCA_057657825.1 sums to 5.13 Gb of autosomes — correct (NCBI genome 5.7 Gb haploid, hap2; author 2026-10-28).
   `figS_noncoding.R` writes `data/processed/noncoding_sensitivity.csv` (not a `00_prepare_data.R` output).
10. **Numbers audit 2026-11-02 (`worktree-numbers-audit`).** All scripts rerun; `00_prepare_data.R` and
   `tab_reduction.tex` reproduce exactly; unprinted numbers in `scripts/R/audit_numbers.R`. Decisions
   (user, 2026-11-02): (a) Fig. 2 and Fig. S_noncoding b use the multiplicative bound for the global
   factor, as Figs 3, 5 and S_rescaling_linked; small-variance shortfalls are mentioned once in
   Results. (b) Abstract at ~286 words is fine for the preprint. (c) Reused symbols renamed: unannotated
   target fraction φ → ζ; App B μ₃ → 𝔼[a³], CGF argument θ → ψ, copy index → j′, beneficial s → s₊,
   Φ → Pr(a < −1); App C own-value weight m, m̄, m_X → β, β̄, β_X, c̄ → β̃, c_f/c_m → 𝓔_f/𝓔_m,
   c_k → 𝓒_l, route shares w_k → ω_l, route indices → l, l′, v(·,·) → σ²(·,·), L_X/L_f/L_m → A_X/A_f/A_m;
   App D kernel f → 𝒦, its integral F → ℐ, dummy D → ℓ, Λ_L/Λ_U → Λ_linked/Λ_unlinked, "M" unit →
   "Morgans"; App A L → L_target, u → μ_locus, 𝔼[H] → 𝔼[2q(1−q)]. Methods describes the gamma DFE in
   words (no b, β) and Pagel's lambda in words. (d) Flycatcher α = 0.15 stays (closed). (e) Snow voles
   are Graubünden; `tab:S_sources` labels now match Table 1 and the figures; "Superb fairy-wrens" fixed in
   `data/species_EPP.csv`. (f) Quadrature check widened to Z from 1e-9 to 1−1e-9, M 0.005–60
   (`scripts/R/check_q2bar_quadrature.R`; max relative difference 2.4e-12). Not reproducible here:
   `functional_target.R` (LFS GFF objects missing locally); its committed CSV is current. 3,240-fold
   recomputes as 3,270 per population at its own c_MSD (definitional; left).

11. **2026-11-18:** Fig. 1 redrawn with the multiplicative model as the HPD series and `tab_reduction`
   reordered (model, bound, approx.). Closed 2026-11-19 (Fix 5): `sec:res_ceiling` deleted; the
   small-variance ceiling is supplementary. Fixed: Overleaf commit `ee1dabe` had
   reduced three `tab:c` row endings to a lone `\` (broke the build); Fig. 5 "Long-run" axis/legend → "Long-term".

12. **Review 2026-11-18 (user-approved; branch `worktree-review-fixes`, not yet applied to the text).**
   The fix list is **`REVIEW_FIXES.md`** (repo root) and supersedes this file where they differ. Decisions:
   (a) the contribution on the diversity side is the per-population **sizing**; nobody expects $V_A$ to
   explain the deficit, and the text says so before each result. (b) The maintenance verdict is stated with
   its conditions; joint sensitivity (`scripts/R/sens_maintenance_joint.R` →
   `data/processed/maintenance_joint_sensitivity*.csv`; target × hidden tail at $s$ = 0.5 × inflation of
   $\hat V_A$, point convention): 16 of 18 fail at baseline (median ratio 21.5); 12 at ζ = 8%, 1% tail,
   2× inflation (median 1.9; 7 with posterior probability ≥ 0.95); 6 at ζ = 15%, 2% tail, 3× (blue tits ×3,
   hihi Tiritiri, Wytham great tits, hyenas); 0 only at ζ = 15%, 5% tail, 10× (applied 2026-11-19: Methods
   `sec:meth_joint`, DFE caveat in `sec:dfe_methods`, Results `sec:res_msd`, Fig. S_maintenance_joint,
   Discussion ¶1/3/4/6, Fig. 4 caption). (c) `eq:compat` is independent
   of the estimates, so "no single rescaling" restates a known result per population; said explicitly in
   Theory, Results and Discussion ¶6. (d) Machinery (κ, Haldane averaging, linked factor) is cut from the
   main text to definition + one result + effect on the verdict. (e) The small-variance ceiling
   (`sec:res_ceiling`, purple band of Fig. 3) moves to the supplement (applied 2026-11-19). (f) Under a log link
   $\hat V_A = \mathrm{Var}(z)$ exactly (de Villemereuil 2016 Eqs 15–16, `genetics1281.pdf`);
   $e^{\sigma_z^2}-1$ is the total genotypic variance (their Eq. 28), so Theory l.134 is wrong as written.
   (g) Theory and Methods are brought to the register of Results and Discussion; Introduction untouched.
   (h) **Two shares adopted** (`scripts/R/shares.R` → `data/processed/shares.csv`, point convention):
   mutation maintains a median 4.7% of $\hat V_A$ (0.17%–155%; ≥ 100% in snow voles and red squirrels;
   18 populations); $\hat V_A$ accounts for a median 6.9% of the deficit on a logarithmic scale under the
   multiplicative model (1.1%–40%; 9 populations; bound 1.3–41%, small-variance 1.0–15.5%). (i) New title
   (above). (j) Abstract's maintenance claim reworded with its conditions and the joint result (draft in
   `REVIEW_FIXES.md` Fix 1.8). (k) `tab:models` and Fig. 2 panels b, c go to the supplement.
   (l) **Intuition rule (user, 2026-11-19):** each formally defined quantity gets one brief intuitive
   sentence at its definition; elsewhere (Results, appendices, captions) one sentence relates the formal
   result to it; the Discussion presents what the derivations showed on the same footing as what the
   populations showed. `REVIEW_FIXES.md` Fix 8 ($\Omega_i$) and Fix 9 (scan: $R$, `eq:ratio`, $U_d\bar s$,
   $1/(1-\rho)$ and $\overline{Q^2}_i$, δ and "deficit", the scale of $V_A$, $Z = 1$, κ at its ends, and
   three appendix/notation items).
   Staleness: the appendices are in `supp/` at the repo root, not `manuscript/supp/` (Layout below is stale).

13. **Fix 4 applied 2026-11-19 (machinery cut so the verdict leads).** Theory order: `sec:quantity`,
   `sec:msdb`, `sec:unlinked`, `sec:onemodel`, `sec:conditions` (moved up), **one subsection
   "Extensions: mating system and linkage"** (`sec:extensions`, which also carries the old labels
   `sec:mating` and `sec:linkage`), `sec:approx` (bullets one line each). $\kappa_\text{max}$ is now
   defined in `sec:onemodel`; `unlinked_mating`, `eq:kappaB` and `eq:ne_mult_pair` sit in
   `sec:extensions`. Where moved passages went: `tab:models` → `supp/supp_tables.tex` (prints as Table
   S2, before `tab:S_sources`, S3; cited once from `sec:unlinked`); the sex-averaging, nest-productivity,
   Woolliams-regression and Model B rationale sentences were duplicates of Appendix C and were cut; the
   cis/trans and own/partner bookkeeping → Appendix C `app:C_split`; `eq:haldane_avg` (label kept), the
   Haldane-versus-linear rationale, the BGS-kernel substitution and the Buffalo & Kern / Santiago &
   Caballero comparisons → Appendix D `app:D_kernel`; the $M_i \to \infty$ limit → `app:D_limits`; the
   linked $V_{A,\delta}$ and linked-compatibility sentences moved from `sec:conditions` to the end of
   `sec:extensions`; the duplicate account of the two perspectives in `sec:unlinked` cut to one sentence.
   Results `sec:res_linked` is two paragraphs; the bird–mammal, Wytham/Hoge Veluwe and both
   partition-sensitivity passages are in a "Supplementary Results: linkage" note at the top of
   `supp/supp_figures.tex`; Results keeps the chromosomes-on-one-curve sentence (for Discussion ¶3) and
   states once that the linked term is an upper limit on what linkage adds. **Fig. 2 (`Fig2_linked`) is a
   single panel; its old panels b, c are `FigS_omega` b, c** (`fig2_linked.R`). `fig:S_ceiling` now
   prints before `fig:S_kappa`. Methods' midpoint-approximation comparison cut to one clause
   (Appendix D `app:D_linear` already had it). Intro ¶4 lost its two closing map sentences; the Intro's
   last paragraph and the Abstract name the two extensions in one sentence/clause. Follow-up (2026-11-19, user): `tab:linked_limits` moved from
   Appendix D to the end of `supp/supp_tables.tex`, so supplementary tables print in citation order
   (S1 notation, S2 `tab:models`, S3 `tab:S_sources`, S4 `tab:linked_limits`); this file names the
   sources table by label; the linked figure's legend reads $\hat\delta$; the ceiling clause in
   `sec:conditions` no longer uses κ before `sec:extensions` defines it, and `sec:onemodel`'s Jensen
   sentence uses $\kappa_\text{max}$; `sec:res_linked` states its verdict as a share (with linkage,
   4.7–40% of each deficit, median 19%, six mapped deficit populations; 1.2–20% unlinked under the bound).

14. **Figures show the per-population result (2026-11-23, user: "show, not tell").** Printed Figure 2
   (`Fig3_ceiling`) is one row per population of the deficit set on a linear $V_A$ axis: $\hat V_A$ with
   its 95% HPD, $V_{A,\delta}$ (orange diamond, μ CI) and its value with linkage (teal diamond, mapped
   set), on a shaded track from zero to $V_{A,\delta}$; the printed percentage is the share of the deficit
   under the **multiplicative model** (the "deficit" column of `tab_reduction`), while the position along
   the track is the share under the bound (they differ by ≤ 2 points; said in the caption). The curve of
   $V_{A,\delta}$ against δ is `supp/FigS_required` (`fig:S_required`, prints as S1, cited from Theory at
   `eq:vamax_mult`; linkage curves solid for birds, dashed for mammals; no rug, ticks or dotted lines).
   **The observed ratio / required variance has one symbol** in Figure 3 (`Fig2_linked`), its gene-count
   twin and `FigS_gap`; which π is a species mean and which comes from another population is stated only
   in Methods `sec:pi_methods` (none is from a focal study population). Legends of the new figures name
   model and statistic only. Staleness: Results `sec:res_deficit` gives the bound share as "1.3 to 41%"
   and `sec:res_linked` as "1.2 to 20%" for the same minimum (great tits, Hoge Veluwe, 1.249%); not fixed.

15. **Appendices lettered in order of first citation (2026-11-23, user).** A = MSDB and $s^*$
   (`app:msdbapp`, formerly D), B = unlinked effective size (`app:unlinkedapp`, formerly A), C = mating
   system (`app:matingapp`, formerly B), D = linked factor (`app:chromosapp`, formerly C). File names,
   `app:X_`/`eq:X_` label prefixes, R comments and every letter in this file (dated notes included) use
   the new letters; `scratch.tex` keeps the old ones. Prose cites an appendix only by `\ref`, never a typed
   letter, so a future reorder needs only the `\input` order and the prefixes.

16. **Fig. 4 panel b (2026-12-04, user, after a colleague's suggestion).** The text column of
   $P(s^* > \bar s)$ became a panel with three probabilities per population: baseline, moderate and
   stronger joint scenarios, read from `maintenance_joint_sensitivity_bypop.csv` (one set of draws).
   The posteriors are not redrawn per scenario: target and inflation slide $s^*$ rigidly on the log
   axis, and the tail moves $\bar s$, not $s^*$. Figure now 170 × 142 mm at `\textwidth`.
   **Superseded 2026-12-09:** panel b shows baseline and moderate only (main text carries only the
   moderate scenario); the stronger scenario lives in Fig. S_maintenance_joint and Supplementary Results.

17. **Submission compaction (2026-12-09, user adopted a diagnosis; branch `worktree-submission`).**
   Criterion: a check stays in the main text only if it changes a verdict or the wording of a claim;
   otherwise one clause and a pointer to a Supplementary Results/Methods note. Decisions:
   (a) **One currency per test.** Diversity effect: $N_e/N$ under the multiplicative model. Diversity
   test: share of the deficit (log scale, multiplicative model) and $V_{A,\delta}$ (Fig. 2). Maintenance:
   share maintained $U_d\bar s/\hat V_A$ and $s^*$ with $P(s^*>\bar s)$ (Fig. 4). Compatibility:
   $c_\text{MSD}$, $c_\text{div}$ (Fig. 5) and the 108–1,890× gap. Main text no longer quotes shortfall
   factors, the $N_c$-overstatement factor, $s^*/\bar s$ = 21, joint "median ratio" values, $P(s^*>1)$,
   verbal restatements of $c$, or the $c \approx 3.9$ crossing (all in `supp/supp_results.tex`).
   (b) **One form per statement:** model for what the estimates predict, bound for what a deficit
   requires; small-variance approximation named once in `sec:res_unlinked` (Charlesworth & Jensen
   anchor), otherwise Table 1 and the supplement. Direct μ in the main text; phylogenetic μ in the
   supplement (new number: same 16 fail, median share maintained 6.5%).
   (c) Linkage and mating system are checks on the diversity result: Results linkage is one paragraph
   in `sec:res_deficit` (label `sec:res_linked` kept); `Fig2_linked` → `supp/FigS_linked`
   (`fig:S_linked`); Theory `sec:extensions` one short subsection; displays `eq:Q` ($r_{mf}$ form),
   `unlinked_mating`, `total_red`, `linked_penalty`, `eq:genome_linked` moved to Appendices B–D with
   labels unchanged. (d) `tab:c` cut; `sec:approx` cut (Supplementary Methods, `supp/supp_methods.tex`,
   with the four opposite-direction factors). (e) Theory drops Jensen, the √N limit, $r_{mf}$, weak
   selection, which-$N_e$ detail, $Z > 1$ (appendices). (f) Only the moderate joint scenario in the
   main text (Results, Discussion ¶4, Abstract, Introduction); the maintenance verdict is "firm" in the
   7 populations with $P \ge 0.95$ under it and provisional for the median. (g) Supplementary notes
   split into `supp/supp_methods.tex` (approximations), `supp/supp_methods_data.tex` (data and inputs
   moved from Methods), `supp/supp_results.tex` (diversity, linkage, maintenance), all `\input` from
   `supp_figures.tex`. Main text 14,800 → 10,340 words (scratch counter: comments, math as one token);
   Theory 2,606, Methods 2,395, Results 1,837, Discussion 1,945, Introduction 1,312 (merges only),
   Abstract 249. **Open:** Theory, Methods, Discussion and Introduction are ~1,100 words over the
   diagnosis targets; the remainder needs content cuts (candidates listed in the 2026-12-09 hand-off).
   Table S2 (`tab:S_sources`) could gain a DFE column (the
   assignment is in `supp_methods_data.tex` and `data/dfe_assignment.csv`).
   **Section-level pass (2026-12-09, user list, all items verified):** Abstract without the set sizes;
   Introduction ¶2–3 merged (Woolliams, "theories of drift differ" and two-perspectives sentences cut,
   so LD is now defined only in Theory); `eq:VA_MSD` → Appendix A, the retention block with `eq:Z` →
   Appendix B (`app:B_Z`), `total_red` → Appendix D (`app:D_total`); two-levels, total-genotypic-variance
   and demographic-ratio sentences cut from Theory (N_eV dropped from the notation table); Results
   `sec:res_unlinked` has two sentences on model vs approximation, the linkage paragraph has only the
   share, required variance and HPD verdict (narrowest margins and the s* refit in Supplementary Results),
   single-factor counts and the bird–mammal hinge in Supplementary Results, Fig. 1 and 4 captions halved;
   Methods provenance in notes under Table S3, `tab:bias` is Table S4 (`tab:linked_limits` now S5), the
   Corsican passage and bird-density recomputation in Supplementary Methods; Discussion ¶3 halved, ¶4
   without the re-listed scenarios, ¶5 without the blue tits, ¶6 without the narrowest-margins and
   "unknown direction" sentences (engen2005 and charmantier2016 no longer cited). Two list items were
   deliberately not applied because the user's own additions of the same day override them: the
   70–95% finite-population sentence stays in Results (addition 2), and the stronger joint scenario is
   not reinstated as a clause (addition 4). Main text now 9,401 words (Abstract 244, Introduction 1,169,
   Theory 2,361, Methods 2,282, Results 1,736, Discussion 1,609).

18. **Over-telling pass (2026-12-10, user list; branch `worktree-tighten`).** Theory `sec:linkage` is the
   mechanism in words only (longer association; variance from the pedigree, persistence from the DFE and map;
   linkage only lowers diversity; the linked term is an upper limit); $f_i$, $Z_k$, $\overline{Q^2}_i$, $\nu_k$,
   $\Omega_i$, $\overline\Omega$ are defined in Methods `sec:linked_methods` with pointers to Appendices B and D
   ($\rho$ survives only in the notation table and Table S4). The Model B / 9/8 sentence, the multiplicative-
   fitness parenthesis in the $Q = 2$ derivation and the Table S2 pointer are cut from Theory; `tab:models` is
   now cited from Appendix B `app:B_first` and prints as **Table S4** (order: S1 notation, S2 `tab:S_sources`,
   S3 `tab:bias`, S4 `tab:models`, S5 `tab:linked_limits`). The known result behind `eq:compat` is said once in
   Theory (with "at most 4%") and once in Results (the 0.6–5% sentence); Results `sec:res_rescaling` reports only
   the 108–1,890× gap, the $c_\text{MSD}$/$c_\text{div}$ ranges moved to Supplementary Results: linkage. The
   70–95% finite-population sentence is out of Results (already in Supplementary Results: diversity). Fig. 2
   caption ~60 words (no track-position explanation). Introduction ¶3 opens on maintenance ("Selection depletes
   heritable variance in fitness unless some process replenishes it"); "mapped population" → "population with a
   linkage map" in Abstract and Introduction (Results/captions keep "mapped", defined in Methods). Single-author
   voice everywhere: no "we/our" in Abstract, Theory, Discussion or supplementary notes. Discussion ¶3 and ¶5
   long sentences split. Main text 9,079 words (Abstract 247, Introduction 1,157, Theory 2,091, Methods 2,393,
   Results 1,584, Discussion 1,607).

## Venue and prose authority

- **GENETICS (GSA)**; fallbacks Am Nat, Evolution Letters. Figures follow `scripts/R/theme_genetics.R`
  (lowercase panel letters, vector PDF, 7–8 pt Arial, colour-vision-safe, "Species (Location)" via
  `pop_label()`).
- **Preprint send list:** Aaron Ragsdale (UW–Madison), Arslan Zaidi (U Minnesota).
- **Poster** (`poster/`, MWPG 2026) is **frozen** and one framing behind. Do not edit
  `poster/make_poster.py` or `scripts/R/poster_figs.R` unless asked.
- **Prose authority: `walid_authorial_style_guide.md`** (repo root, untracked). Mechanism-first
  subjects, colon-delivered definitions, named systems, consequences not wrap-ups, few em-dashes.
  Generated sentences are scaffolding; the voice is the author's. **The style guide's Appendix is a
  voice benchmark, not a claims source** — several of its sentences assert retired claims.
- GENETICS exemplar: `iyag180.pdf`.

## The model in one screen

1. **Unlinked baseline** — genome-wide $V_A$ depressing $N_e$ (small-variance form and
   multiplicative model, one model family matching Bonnet's log link), then **the two tests as limits
   on $c$** (`sec:conditions`), before any extension.
2. **Mating-system scalar κ(α)** — modulates the unlinked term by EPP rate α; changes the variance a
   deficit requires at most twofold. Main text: definition in words, limits 2 and 9/8, bound at
   $\kappa_\text{max}$ (`eq:kappaB` and `unlinked_mating` displayed in Appendix C since 2026-12-09).
3. **Linked term** — chromosome-local variance $v_i$ over map length $M_i$, via position-averaged
   $\overline{Q^2}$ (derivation and `eq:haldane_avg` in Appendix D); exponential composite
   $(N_e/N)_i = \exp\{-[\kappa_\text{cis}\overline{Q^2}_iv_h + Q^2(\kappa V_A - \kappa_\text{own}v_h)]\}$,
   so Ω ≤ 1 is immediate.

## Layout

```
project#3/
├── alldistzip                 # Bonnet et al. 2022 MCMCglmm posteriors (load()ed)
├── science.abk0853_data_s1/   # Bonnet pedigree archive (raw LBS, Ainv_*) — NOT diversity data
├── scripts/R/
│   ├── 00_prepare_data.R → data/processed/  (read via load_data.R)
│   ├── kappa.R           # κ, Q, N_e/N functions — single source, source it, never re-type
│   ├── linked.R          # linked analysis (DFEs, Haldane Q², ne_linked)
│   ├── theme_genetics.R  # figure style
│   ├── fig1_unlinked.R … fig5_rescaling.R → main/Fig1–5
│   ├── fig2_linked.R → supp/FigS_linked (main panel, since 2026-12-09), FigS_omega, FigS_linked_fgene
│   ├── fig3_ceiling.R also → supp/FigS_required, FigS_ceiling
│   ├── figS_gap.R, figS_rescaling_linked.R → supp/
│   ├── tab_reduction.R   → manuscript/tables/tab_reduction.tex
│   ├── sens_maintenance_joint.R → data/processed/maintenance_joint_sensitivity*.csv,
│   │                       supp/FigS_maintenance_joint (joint target × tail × inflation)
│   ├── unlinked.R, data_gen.R, data_gen_2.R, supp_fig.R   # LEGACY (see Rules)
│   └── poster_figs.R     # poster only
├── data/                  # species_EPP.csv, epp_sources.csv, dfe_assignment.csv,
│                          #   pi_literature.csv, master_chromosome_recomb_data.csv, processed/
│   └── raw/               # ARCHIVE, not input
├── genomic_data/          # NCBI annotations (gitignored)
├── main/                  # main-text figures
├── supp/                  # supplementary figures + appendix_A–D.tex, notation.tex,
│                          #   supp_figures.tex, supp_tables.tex (\input from _main.tex);
│                          #   supp_methods.tex, supp_methods_data.tex, supp_results.tex
│                          #   (\input from supp_figures.tex)
├── poster/                # frozen
└── manuscript/
    ├── _main.tex          # ROOT. latexmk -pdf manuscript/_main.tex (from repo root)
    ├── abstract, introduction, theory_model, methods_materials, results,
    │   discussion, add_info .tex     # WORKING COPIES — edit these
    ├── tables/, references.bib (shared, growing — extend, never replace)
    ├── main.tex           # old Overleaf root; delete once Overleaf points at _main.tex
    ├── scratch.tex        # STALE since 2026-10-17 — do not edit
    ├── scratch_ulises.tex # parked rigorous MSD derivation; do not fold in unless asked
    └── scratch_review.tex, rho_mf_derivation.tex, figures/, misc/   # history; do not action
```

## Rules

1. **The section files under `manuscript/` are authoritative**; `scratch.tex` is stale. Where R code
   and the manuscript disagree, the code is stale and is updated to match.
2. **Run R from the repo root.** Figure scripts write into CWD or `main/`/`supp/`; check before
   assuming a committed TIFF traces to a same-named script.
3. **Legacy scripts:** `data_gen.R` is not the linked pipeline and cannot run clean (line 479 drops
   `mu_1` and selects nonexistent `Species.y`; fix = match line 86). Its Z (`1 - Vm/Va`), hardcoded
   `s_het`, 20 Mb filter and CNE multipliers are stale. `unlinked.R` must be sourced before it.
   `data_gen_2.R` hardcodes a wrong `root_dir` (guarded).
4. **Figures are wired** in the `_main.tex` tree: four main figures in `results.tex`, the supplementary
   figures in `supp/supp_figures.tex` (in order of first citation), cited by `\ref`. Printed Figures 1–4
   are `Fig1_unlinked`, `Fig3_ceiling` (label `fig:ceiling`, least $V_A$ each deficit requires),
   `Fig4_selection` and `Fig5_rescaling`; `Fig2_linked` became `supp/FigS_linked` (`fig:S_linked`) on
   2026-12-09; file names were not changed. `fig3_ceiling.R` also writes
   `supp/FigS_required` (`fig:S_required`, the curve of $V_{A,\delta}$ against δ) and `supp/FigS_ceiling`
   (`fig:S_ceiling`, the small-variance ceiling).
5. **Model conventions in code:** κ only from `kappa.R`. Any "V_A needed for a deficit" uses
   `vamax_mult` with `kappa_mult_bound` (= $\kappa_\text{max}$), never the first-order inversion.
   Code names differ from manuscript symbols: `G`/`G_correct`/`G_sym` mean $Z$; `Qu2()` is $Q^2$;
   `kappa_pair(..., rho)` is $r_{mf}$, its `Phi` is Ψ. `reduction_Gsym` is kept only for the B.4
   remark. $v_i = V_A f_i$, halved ($v_h$) for the focal haplotype.
6. **Never end an Edit insertion with a comment line in the middle of a paragraph** — it swallows
   the following prose into a LaTeX comment.
7. **Build check:** `latexmk -pdf manuscript/_main.tex`; confirm zero undefined references/citations
   in the log (exit 0 is not enough), then `latexmk -c`. Built PDFs are gitignored.

## Build / run

R 4.6.0 and Python 3.14 on PATH. TinyTeX at `%APPDATA%\TinyTeX`; install missing `.sty` explicitly
(`tinytex::tlmgr_install(...)`) and restart the shell afterwards.

## Git workflow

- **Work in a worktree under `.claude/worktrees/`, commit there; merge into `main` and push only when
  the user explicitly asks.** One worktree per thread, merged or abandoned promptly; tag abandoned
  tips `archive/<name>` before deleting.
- Uncommitted changes in the main checkout (typically this file) block merges — say so at hand-off.
- **Overleaf:** commit and push local work *before* syncing. Sequence that works: push from Overleaf
  → conflict branch → merge locally, push `main` → pull into Overleaf. On 2026-09-03 a GitHub Desktop
  auto-stash was dropped and swept up all uncommitted work (tag `recovery/stash-2026-09-03`). If it
  recurs: find the hash via `git reflog`/`git fsck --lost-found`, tag immediately, restore file by
  file (`git checkout <tag> -- <paths>`), never `stash pop`.
- Google Drive lock files (`~$*`) appear routinely; `~$species.xlsx` and `~$unlinked.pptx` are tracked
  and should probably be `git rm --cached` (needs a decision). Large TIFFs are committed; `*.fna`/`*.gff`
  go through LFS.

## Sign-off process (`/signoff`)

At the end of every session, report each item explicitly:

1. **Record decisions** here with the date — a decision only in the transcript did not happen.
2. **Record newly found staleness** (code ↔ manuscript, or internal), even if not fixed.
3. **State what changed** in the manuscript this session and what is next.
4. **Check the build** (Rule 7).
5. **`references.bib`:** new entries verified against Crossref; flag `% UNVERIFIED:` otherwise.
6. **Git state:** `git status --short`; do not commit unless asked; flag lock files and conflict copies.
7. **Hand off:** the single next action and blocking unknown; keep **Missing / open work** current.
   Keep this file compact: record the decision, not the session narrative.
