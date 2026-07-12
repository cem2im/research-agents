# Biomarker Device Concepts — Dagdeviren (MIT) × Harvard GI & Endocrinology

**Status:** Living document — iteration loop active. Last iteration: 2026-07-12 (Iteration 3).
**Goal:** Land a small set of fundable, high-impact biomarker-device concepts we can pursue **with Prof. Canan Dağdeviren as MIT PI**, jointly with a **Harvard clinical PI in GI and/or endocrinology**.

---

## 1. What Dağdeviren is doing now (grounding)

Prof. Canan Dağdeviren is a tenured Associate Professor at the MIT Media Lab, where she leads the **Conformable Decoders** group and is faculty lead for the Media Lab **Women's Health (WHx)** program. Her thesis: the body emits *coded physical patterns* (motion, pressure, sound, electrical, biochemical), and conformable materials/devices can decode them into signals, therapy, and energy.

**Her device platforms (what she can actually build):**

| Platform | What it does | Key reference |
|---|---|---|
| **Ingestible flexible piezoelectric sensor** | Self-powered sensing of gastric/intestinal contractions; adheres to stomach wall, lasts ~2 days | *Nat. Biomed. Eng.* 2017 (w/ Traverso, Langer, Brigham & Women's) |
| **Conformable ultrasound patch (cUSBr-Patch)** | Wearable deep-tissue ultrasound imaging without a technician; demonstrated for breast | *Sci. Adv.* / EJBH 2023–25; MIT HEALS grant 2025 |
| **Implantable piezo ultrasound stimulator (ImPULS)** | Miniature implant for deep-brain activation | 2024 |
| **MiNDS microfluidic neural probe** | Chronic, local intracerebral drug delivery | *Sci. Transl. Med.* 2018 |
| **Bluetooth-controlled ingestible capsule** | Multi-drug infusion in the GI tract | w/ Traverso, Draper |
| **Piezoelectric energy harvesters** | Harvest mechanical energy from organ motion (heart, lung, diaphragm) to self-power implants | *PNAS* 2014 |
| **Conformable piezo skin patches / e-tattoos** | Blood pressure, pulse, tissue-modulus mapping | *Nat. Rev. Mater.* 2024 (tissue biomechanics) |

**Recent direction (2024–2025):** conformable/wearable ultrasound for screening, implantable piezo stimulation, and a synthesis push ("Conformable Piezoelectric Devices... for Wearable and Implantable Biomedical Applications," *Annu. Rev. Biomed. Eng.* 2025; "Decoding Tissue Biomechanics via Conformable Electronic Devices," *Nat. Rev. Mater.* 2024). Momentum is toward **non-invasive, at-home, continuous organ monitoring**.

**Existing MIT↔Harvard bridge (important):** Her GI work runs through **Giovanni Traverso, MD PhD** — gastroenterologist at **Brigham & Women's Hospital / MGH**, MIT MechE & Koch Institute. That is a *live, proven* MIT–Harvard collaboration channel we can build on rather than start cold.

---

## 2. The whitespace (why now)

We are in the **GLP-1 / incretin era**. Obesity, T2D, MASH, and gastroparesis are being reshaped by gut-hormone pharmacology — yet the measurement tools have not kept up:

- **Glucose is the only continuously monitored metabolic analyte (CGM).** There is no continuous readout of the **enteroendocrine axis** (GLP-1, PYY, GIP, ghrelin) that these drugs act on.
- **Gastric mechanics** (accommodation, antral contractility, emptying) — the mechanistic driver of satiety, drug absorption, and the fast-growing problem of **GLP-1–induced gastroparesis** — are measured only with episodic, clinic-bound tests (scintigraphy, breath tests, manometry).
- Dağdeviren already owns the two hardest capabilities here: **in-situ GI mechanical sensing** and **wearable deep-tissue ultrasound**. The gap is precisely where her platforms point.

This intersection — **gut mechanics + gut/metabolic hormones**, GI + endocrinology, MIT device + Harvard clinic — is the sweet spot.

---

## 3. Idea batch (Iteration 1) — scored

Scoring 1–5 (5 = best). **Leverage** = fit to her existing platform; **Whitespace** = novelty/unmet need; **Impact** = clinical/scientific; **Collab fit** = maps cleanly to a Harvard GI *and/or* endocrine PI; **Feasibility** = tractability/effort (5 = low-hanging).

| # | Concept | Leverage | Whitespace | Impact | Collab fit | Feasibility | Tier |
|---|---|:--:|:--:|:--:|:--:|:--:|---|
| 1 | **Gut-hormone "CGM"** — ingestible/mucosa-anchored sensor co-measuring local **GLP-1/PYY/ghrelin** + motility | 4 | 5 | 5 | 5 | 2 | 🚀 Rocket |
| 2 | **Gastric ultrasound patch** — wearable epigastric cUSBr for **accommodation, antral contractility, emptying** | 5 | 4 | 5 | 5 | 4 | 🌱 Flagship |
| 3 | **Closed-loop satiety ingestible** — piezo fill/contraction sensing → on-demand micro-dose or vagal piezo-stim | 4 | 4 | 4 | 4 | 2 | 🚀 Rocket |
| 4 | **Post-bariatric serosal patch** — self-powered strain/motility monitor after sleeve/RYGB | 4 | 3 | 3 | 4 | 2 | 🚀 Rocket |
| 5 | **Conformable neck patch** — at-home **thyroid** nodule volumetry + function correlate | 4 | 3 | 3 | 3 | 4 | 🌱 Low-hanging |
| 6 | **Microneedle ISF metabolic-hormone panel** (cortisol/incretin surrogate) | 2 | 2 | 3 | 3 | 3 | ⚠️ Crowded |

### Top 3 after critique

**#2 — Gastric ultrasound patch (recommended flagship; lowest-risk, high-impact).**
- *Why:* Direct port of her proven cUSBr ultrasound patch from breast → epigastrium. Continuous, non-invasive, at-home imaging of gastric accommodation and emptying — the exact mechanistic readout of GLP-1 drug action and of GLP-1–induced gastroparesis. Replaces scintigraphy/manometry with a wearable.
- *Endocrine hook:* gastric emptying rate is the pharmacodynamic biomarker of incretin therapy; ties directly to obesity/diabetes endocrinology.
- *Harvard PIs:* Brigham/MGH GI motility + endocrine obesity clinic.
- *Adversary flags:* epigastric acoustic window varies with body habitus and gas; requires motion-robust segmentation. Mitigation: her conformable array + on-patch ML; validate against gastric-emptying scintigraphy as gold standard.

**#1 — Gut-hormone "CGM" (highest ceiling; the moonshot).**
- *Why:* No one can continuously measure endogenous incretin secretion in situ. Fuse her ingestible flexible-piezo platform (mechanics + self-powered) with an aptamer/molecularly-imprinted electrochemical front-end for local GLP-1/PYY. Would create the first continuous window on the enteroendocrine axis.
- *Adversary flags:* continuous in-vivo hormone electrochemistry (biofouling, drift, calibration, low pM concentrations, hostile luminal chemistry) is genuinely unsolved — this is a multi-year, high-risk program. Stage it: (a) ex-vivo/organ-on-chip sensor, (b) acute anesthetized large-animal, (c) chronic. Pair with #2 as the near-term win.

**#3 — Closed-loop satiety ingestible.**
- *Why:* Marries her piezo GI sensing with her Bluetooth drug-delivery capsule into a sense→actuate loop for appetite/metabolic control; strong story but depends on #1/#2 sensing maturity. Position as the "vision" aim.

---

## 4. Recommended shape of the collaboration

- **MIT PI:** Dağdeviren (device design, conformable ultrasound/piezo, energy harvesting).
- **Harvard clinical co-PIs:** a **GI motility** physician (Brigham/MGH — Traverso is the warm intro) **+** an **endocrinology/obesity-medicine** physician (MGH Weight Center / Brigham endocrine).
- **Lead concept to pitch:** **#2 gastric ultrasound patch** as the fundable near-term aim, with **#1 gut-hormone sensing** as the high-risk/high-reward aim — a classic NIH "safe aim + reach aim" structure. Both are unambiguously GI **and** endocrine.
- **Funding fit:** NIH NIDDK (obesity/T2D/gastroparesis), NIBIB (device), MIT HEALS, foundation/industry (GLP-1 makers want PD biomarkers).

---

## 5. Iteration log & open questions (for the loop)

**Iteration 1 (2026-07-12):** Mapped her platforms + Harvard bridge; generated 6 concepts; scored; selected #2 (flagship) and #1 (moonshot).

**Iteration 2 (2026-07-12): competitive landscape + named co-PIs — strategy revised.**

*Competitive finding (material):* **Sheng Xu's lab (UC San Diego)** already demonstrated a **wearable ultrasound patch that monitors gastric activity/fullness** and holds a **patent on gastric-fullness monitoring** (US 10,593,231). This is the incumbent for skin-worn gastric ultrasound. **Implication: idea #2's novelty as "wearable gastric ultrasound" is weaker than Iteration 1 assumed — Whitespace drops 4→2 if pitched generically.**

*Two ways to keep #2 defensible against Xu:*
- **Reframe the biomarker, not the modality.** Xu's demos target gastric *fullness/volume*. The unmet, drug-relevant readout is **gastric emptying *rate* + antral contractility as the pharmacodynamic biomarker of GLP-1 therapy and of GLP-1–induced gastroparesis** — validated against scintigraphy, in an endocrine/obesity cohort. That is a clinical-question moat, not a hardware moat (Whitespace recovers to ~3–4).
- **Play to what is uniquely hers.** Xu is skin-surface only. Dağdeviren's signature is the **intraluminal, self-powered, tissue-adherent** device (2017 ingestible piezo). A **gastric-adherent / ingestible motility+emptying sensor** reaches where a skin patch cannot and is harder to copy — this nudges the portfolio toward a **#1/#2 hybrid**: an ingestible motility sensor as the near-term, uniquely-hers companion biomarker to incretin action, with luminal hormone sensing as the reach aim.

*Named Harvard co-PI shortlist (to confirm interest/grants next iteration):*
- **GI / motility:** **Walter W. Chan, MD MPH** — Director, Center for GI Motility, Brigham & Women's. **Giovanni Traverso, MD PhD** — Brigham/MGH + MIT (warm intro, already co-authored her GI work).
- **Endocrine / obesity medicine:** **Fatima Cody Stanford, MD MPH** — MGH Weight Center, Division of Endocrinology (neuroendocrine), Harvard Med; active in GLP-1/obesity. (Also scan MGH Weight Center GI–endocrine faculty.)

*Revised recommendation:* Lead with the **uniquely-hers ingestible/gastric-adherent motility→emptying biomarker** (differentiates from Xu, leverages her 2017 platform, endocrine PD framing) as the fundable aim; keep **luminal gut-hormone sensing** as the reach aim. Co-PIs: Chan or Traverso (GI) + Stanford (endocrine).

**Iteration 3 (2026-07-12): publication check + whitespace + co-PIs confirmed → Specific Aims drafted.**

*Publication check (decisive):* Her post-2017 device output is the **conformable phased-array bladder-volume ultrasound patch** (*Nature Electronics* 2023) and the **breast patch** (*Science Advances* 2023) — and **nothing on GI/gastric/hormone since the 2017 ingestible**. Two consequences:
- The gastric lane is **open in her own hands** — she has not started it.
- The **bladder patch is the key transferable asset.** It proves *internal-organ volumetry* with her conformable array, so **gastric volume/emptying is a direct in-house port** (bladder → stomach is a much stronger, more defensible move than breast → stomach, and differentiates from Xu on both the array and the clinical question). **This promotes the conformable gastric ultrasound patch back to primary fundable aim.**

*Whitespace confirmed + near-term indication found:* GLP-1–induced delayed emptying is now a documented **pre-procedure aspiration risk** — clinicians already perform *point-of-care gastric ultrasonography* to assess it (e.g., trial NCT06388213), and GLP-1's motility effects are reviewed in *Endocrinology* 2024 (bqae155). But **no continuous/wearable device quantifies gastric emptying *rate* as a PD or safety biomarker.** That gives the flagship **two indications**: (a) GLP-1 pharmacodynamic monitoring, and (b) **pre-procedure aspiration-risk screening** — a concrete, near-term, reimbursable use case with a ready clinical adoption path.

*Co-PIs confirmed:*
- **Walter W. Chan, MD MPH** — Director, BWH Center for GI Motility; Harvard Assoc. Prof.; part of an **NINDS P01** consortium. → GI-motility co-PI, aspiration-risk/motility validation.
- **Fatima Cody Stanford, MD MPH** — MGH Weight Center (Endocrinology/Neuroendocrine); anchored in **Harvard's Nutrition Obesity Research Center (NORCH)**; high-profile GLP-1/obesity clinical voice (NEJM/Lancet). → endocrine co-PI, obesity/GLP-1 cohort.
- Warm intro / device-clinical bridge: **Giovanni Traverso** (BWH/MGH + MIT), already co-authored her 2017 GI work.

### Draft Specific Aims — "Conformable Gastric Dynamics Patch as a Pharmacodynamic Biomarker for GLP-1 Therapy"

**Aim 1 — Build & validate the device (MIT, Dağdeviren).** Adapt her conformable phased-array ultrasound patch (bladder/breast-proven) to the epigastrium; develop motion-robust on-patch ML to segment the gastric antrum and compute **emptying rate (T½), accommodation, and antral contractility** continuously. Validate in phantoms and healthy volunteers against **gastric-emptying scintigraphy** (gold standard) and standard point-of-care gastric ultrasonography.

**Aim 2 — Clinical validation as a GLP-1 PD + safety biomarker (Harvard).** In an obesity/T2D cohort on GLP-1 receptor agonists (**Stanford / MGH Weight Center & NORCH**), correlate patch-derived emptying with drug dose/titration, satiety, and delayed-emptying/gastroparesis symptoms; in parallel, test **pre-procedure gastric-content / aspiration-risk assessment** against clinical ultrasonography (**Chan / BWH GI Motility**).

**Aim 3 — Reach: uniquely-hers intraluminal companion.** Integrate her **self-powered ingestible / gastric-adherent piezoelectric motility sensor** (2017 platform) for intraluminal ground truth, and prototype **luminal gut-hormone (GLP-1/PYY) electrochemical sensing** toward the first continuous readout of the enteroendocrine axis. *(High-risk; staged ex-vivo → acute large-animal → chronic.)*

*Funding fit:* NIH **NIDDK** (obesity/T2D/gastroparesis) + **NIBIB** (device); MIT **HEALS**; NORCH pilot; GLP-1 industry (they need PD/safety biomarkers). Structure = NIH "safe aim (patch) + reach aim (luminal sensing)."

**Convergence status:** The lead concept, its differentiation, named co-PIs, dual clinical indications, and a 3-aim structure are now in place. **Remaining open item before this is pitch-ready:** pressure-test Aim 3's luminal hormone-sensing chemistry (biofouling, pM sensitivity, calibration) against the latest continuous-sensing literature — the only piece still at "assertion" rather than "evidenced." Next tick handles that, then the loop can stop.

*(Sources for Iterations 1–3 captured in the PR description and commit history.)*
