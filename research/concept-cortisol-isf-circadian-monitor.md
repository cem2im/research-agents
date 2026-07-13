# Concept One-Pager — Microneedle-ISF Cortisol Circadian Monitor
## A "CGM for cortisol" for adrenal disorders (reframed from "cortisol through blood")

**Draft:** 2026-07-12 · **Status:** scored second endocrine concept (side-bet to the gastric-dynamics patch flagship) · **Companion to** `dagdeviren-gi-endocrine-biomarker-devices.md` (Branch B).

---

### The reframe (why not blood)
The original ask was "cortisol through blood." Blood is the gold standard but the worst matrix for a *continuous* device — it forces an intravascular/implantable sensor with thrombosis/infection risk and a heavy regulatory path. **Interstitial fluid (ISF) via a microneedle patch** gives ~the same information at a fraction of the risk: cortisol sits in ISF near plasma-free-cortisol levels, sampling is painless, and — decisively — **ISF is the only matrix samplable during sleep**, which is exactly when you must capture the **midnight cortisol nadir** that defines adrenal circadian pathology. So: same biomarker, right matrix.

### Why the chemistry is de-risked
Cortisol is a **~362 Da small molecule** — inside the **<1 kDa** sweet spot for electrochemical-aptamer (E-AB) sensors (the size wall that blocked the incretin reach aim does *not* apply). Continuous cortisol E-AB sensing is already shown in **undiluted human serum** (LOD ~0.17 nM, range 1–1000 nM, LC/MS-concordant) and in microneedle-ISF prototypes (<8% signal drift over 3 h in artificial ISF). The remaining work is **chronic in-vivo stability, antifouling, and calibration** — hard but not frontier-impossible.

### Clinical target (pure endocrine, genuinely unmet)
- **Cushing's syndrome:** diagnosis hinges on **loss of circadian rhythm** and elevated late-night cortisol. Current tests (late-night salivary cortisol, 24-h urinary free cortisol, dexamethasone suppression) are cumbersome and snapshot-only. A continuous circadian trace would be a step-change diagnostic *and* a tool to study whether restoring rhythm improves outcomes.
- **Adrenal insufficiency / Addison's / CAH:** replacement glucocorticoids are titrated to a rhythm the patient can't see. Continuous cortisol = **closed-loop-ready dosing feedback** (the insulin/CGM analogy).

### Device concept (where Dağdeviren fits — and where she doesn't)
- **Hers to own:** the **conformable, skin-adherent microneedle patch** (form factor, painless ISF access, chronic wear), low-power/**energy-harvesting** packaging, and on-patch electronics/ML for circadian-trace extraction — building on her microneedle/microfluidic (MiNDS) and conformable-electronics heritage.
- **Not hers — needs a co-I:** the **aptamer/antifouling biorecognition chemistry** is the scientific core and belongs to a sensor-chemistry collaborator (Plaxco/Soh/Wang/Gao-type group). This is the honest gap: without a chemistry co-PI, this concept is not Dağdeviren-led science, only Dağdeviren-integrated hardware.

### Team
| Role | Candidate | Contribution |
|---|---|---|
| MIT PI (device) | **Canan Dağdeviren** | Conformable microneedle patch, packaging, energy harvesting, on-patch ML |
| Sensor-chemistry co-PI (**required**) | E-AB / aptamer specialist (TBD) | Cortisol aptamer, antifouling, chronic calibration |
| Harvard endocrine co-PI | **Beverly M.K. Biller, MD** (MGH Neuroendocrine Clinical Center; Cushing's) — center dir. **Karen K. Miller, MD** | Cushing's / adrenal-insufficiency cohorts, circadian endpoints, gold-standard benchmarking |

### Differentiation vs. the field
An active trial — **NCT06980753**, continuous ISF steroid monitoring with nanoparticle-enhanced biosensors for adrenal disorders — is already in this space (validates need, but also a competitor). Our edges: (1) **Dağdeviren's conformable, low-profile, chronic-wear patch** vs. bench-grade wearables; (2) explicit **circadian-trace (rhythm-shape) analytics**, not just point cortisol; (3) a **top Cushing's center** (MGH Neuroendocrine) for gold-standard validation.

### Mini Specific Aims
- **Aim 1 (MIT + chemistry co-I):** integrate a cortisol E-AB/microneedle sensor into a conformable, energy-harvesting patch; achieve ≥72-h stable ISF cortisol tracking with automated circadian-trace extraction; validate vs. LC-MS/serum in vitro and in a pilot.
- **Aim 2 (Harvard, Biller/MGH):** in Cushing's and adrenal-insufficiency cohorts, test whether the patch's **late-night cortisol and rhythm metrics** discriminate disease and track replacement dosing vs. standard tests.
- **Aim 3 (reach):** closed-loop signaling — flag dosing windows for adrenal-insufficiency patients from the live circadian trace.

### Scored (same rubric as the main brief)
| Leverage | Whitespace | Impact | Collab fit | Feasibility | Tier |
|:--:|:--:|:--:|:--:|:--:|---|
| 2 (integrator, not originator) | 3 (active competitor) | 4 (Cushing's/AI unmet) | 3 (endocrine-only; **needs chemistry co-PI**) | 3 (chemistry easy, chronic ISF hard) | 🌗 Credible side-bet |

### Recommendation
Pursue **only if a sensor-chemistry co-PI joins** — then it's a clean, fundable pure-endocrine program with a marquee clinical partner. Otherwise keep it logged. **Lead remains the gastric-dynamics patch** (uniquely Dağdeviren's, keeps GI *and* endocrine together). A tidy portfolio pitch: *lead with the gastric patch; offer the cortisol monitor as the second endocrine device once the chemistry partner is in place.*
