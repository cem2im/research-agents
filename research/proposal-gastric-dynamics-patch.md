# Proposal Narrative (Working Draft)
## Conformable Gastric-Dynamics Patch: A Non-Invasive Pharmacodynamic and Safety Biomarker for GLP-1–Era Care

**MIT PI:** Canan Dağdeviren (Media Lab, Conformable Decoders) · **Harvard co-PIs:** Walter W. Chan (BWH, GI Motility) + Fatima Cody Stanford (MGH Weight Center / NORCH, Endocrinology) · **Bridge:** Giovanni Traverso (BWH/MGH + MIT)
**Mechanism target:** NIH R01 (NIDDK + NIBIB) · safe-aim/reach-aim structure · **Draft date:** 2026-07-12

> Companion to `dagdeviren-gi-endocrine-biomarker-devices.md` (idea-iteration log). This document turns the converged concept into a proposal-shaped narrative.

---

## Specific Aims (one page)

Gastric emptying is now one of the most clinically consequential — and least measurable — variables in medicine. GLP-1 receptor agonists (**>54 million U.S. prescriptions in ~3.5 years and climbing**) act *through* delayed gastric emptying to produce satiety, and that same delay drives their dominant safety concerns: nausea/vomiting during titration, and **retained gastric contents that raise peri-procedural aspiration risk** for any patient on the drug. Yet the gold standard for measuring emptying — 4-hour **scintigraphy** — is radiation-based, costs a half-day, is offered to the validated protocol by only ~58% of institutions, and is confined largely to tertiary motility centers. There is **no continuous, ambulatory, radiation-free way to measure gastric emptying** at the point of care or at home. This proposal builds one, by porting Dağdeviren's proven conformable phased-array ultrasound patch (already demonstrated for **bladder-volume** monitoring, *Nat. Electronics* 2023) from the pelvis to the epigastrium.

**Aim 1 — Engineer and validate a conformable gastric-dynamics patch (MIT).** Adapt the conformable phased-array ultrasound patch to the epigastric acoustic window; develop motion- and habitus-robust on-device segmentation of the gastric antrum to compute **emptying rate (T½), post-prandial accommodation, and antral contraction frequency/amplitude** continuously over a standard test meal. *Validation:* phantoms + healthy volunteers, benchmarked against **4-hour gastric-emptying scintigraphy** (gold standard) and standard point-of-care gastric ultrasonography. *Success:* T½ agreement within clinically accepted limits (Bland–Altman) across body-habitus strata.

**Aim 2 — Establish clinical utility as a GLP-1 pharmacodynamic and safety biomarker (Harvard).**
- *2a (endocrine, Stanford/MGH Weight Center & NORCH):* In an obesity/T2D cohort initiating/titrating GLP-1 RAs, test whether patch-derived emptying tracks **dose, symptom burden (nausea), and weight response** — i.e., functions as a titration-guiding PD biomarker.
- *2b (GI safety, Chan/BWH GI Motility):* In patients on GLP-1 RAs presenting for endoscopy/surgery, test whether a **single point-of-care patch reading predicts retained gastric contents** better than the current fasting-time heuristic — a direct **aspiration-risk** decision aid.

**Aim 3 (reach) — Toward a continuous enteroendocrine readout (MIT + Harvard).** Integrate Dağdeviren's **self-powered ingestible/gastric-adherent piezoelectric motility sensor** (her 2017 platform) for intraluminal ground-truth, and prototype **hormone sensing in serosal/mucosal interstitial fluid** (blood-adjacent, where 2024–25 electrochemical-aptamer advances transfer) — or a **<1 kDa small-molecule surrogate** of enteroendocrine activity — as a staged path (gut-organ-on-chip → acute large-animal) toward the first continuous window on the GLP-1/PYY axis. *Explicitly high-risk; see Approach 3.*

**Impact:** A wearable that makes gastric emptying a routine, continuous vital sign would (i) let endocrinologists titrate GLP-1 therapy to a mechanistic readout instead of by symptom trial-and-error, (ii) give a fast, radiation-free aspiration-risk check before anesthesia, and (iii) open, via Aim 3, the enteroendocrine axis that the entire incretin drug class targets.

---

## Significance

**The clinical problem is now population-scale.** GLP-1 RA use has exploded (54.3M U.S. prescriptions, Apr 2019–Oct 2022, and steeper since). Delayed gastric emptying is a *universal* effect of the class — it is the mechanism of satiety — so essentially every user carries some degree of it. Clinical gastroparesis remains uncommon in absolute terms (<1%; relative risk ~3.3–6.1× in obesity cohorts), but the *pre-procedural aspiration risk* from retained contents applies broadly and has already driven professional-society guidance and pre-endoscopy protocol changes.

**Current measurement is a bottleneck.** Scintigraphy — the gold standard — carries low-dose radiation (0.17–0.31 mSv), takes up to 4 hours, costs patients a half-day of work, and is delivered to the validated 4-hour protocol by only ~58% of institutions, concentrated at referral centers. Alternatives (wireless motility capsule/SmartPill, ¹³C breath test) are single-use, indirect, or non-continuous. **No modality provides continuous, ambulatory, radiation-free emptying data** — precisely the readout the GLP-1 era needs for both efficacy titration and safety screening.

**The measurement gap maps onto a device Dağdeviren can already almost build.** Her group has shipped a conformable phased-array ultrasound patch for **internal-organ volumetry** (bladder, *Nat. Electronics* 2023) and deep-tissue imaging (breast, *Sci. Adv.* 2023). Gastric antral tracking is the same physics on an adjacent organ — an in-house port, not a new platform.

## Innovation

1. **New biomarker from an existing modality.** The competing wearable gastric-ultrasound work (Xu lab, UCSD) targets *fullness/volume*; we target the clinically actionable **emptying *rate*, accommodation, and antral contractility** and validate them against scintigraphy in drug-relevant cohorts. The moat is the clinical question and the validation, not the transducer.
2. **In-house internal-organ port.** Bladder→stomach reuses her own conformable array and volumetric ML — a credible, de-risked engineering path with real preliminary data.
3. **Dual indication in one device:** endocrine PD titration *and* GI aspiration-risk screening — two funding lanes (NIDDK + NIBIB) and two clinical champions.
4. **Reach toward the enteroendocrine axis.** Aim 3 couples her self-powered ingestible motility platform with emerging continuous-sensing chemistry — a first, staged attempt at continuously reading the hormone axis the whole drug class acts on.

## Approach (per aim)

**Aim 1 — device + validation.**
- *Preliminary data to cite:* bladder-volume patch (*Nat. Electronics* 2023); breast deep-tissue patch (*Sci. Adv.* 2023); 2017 ingestible GI motility sensor (*Nat. Biomed. Eng.*).
- *Build:* epigastric conformable phased array; antral-segmentation ML robust to respiration, gastric gas, and body habitus; compute T½, accommodation, contraction frequency/amplitude.
- *Validate:* phantoms → healthy volunteers vs. 4-h scintigraphy + point-of-care ultrasonography; Bland–Altman across habitus strata.
- *Pitfalls/alternatives:* epigastric acoustic window degrades with obesity and luminal gas → mitigate with conformable multi-element coverage, acoustic coupling design, and gas-aware ML; if absolute T½ is hard, fall back to a validated **relative/index** measure sufficient for titration and pre-procedure triage.

**Aim 2 — clinical utility.**
- *2a cohort (Stanford/NORCH):* GLP-1 initiators/titrators; endpoints = correlation of emptying with dose, nausea burden, and weight trajectory; explore whether emptying predicts responders.
- *2b cohort (Chan/BWH):* GLP-1 patients pre-endoscopy/surgery; endpoint = patch reading vs. endoscopically observed retained contents; compare against fasting-duration heuristic.
- *Pitfalls:* symptom endpoints are noisy → power on objective emptying + retained-contents endpoints; standardize test meal.

**Aim 3 — reach (honest risk).**
- *Evidenced constraints (from iteration log):* electrochemical-aptamer (E-AB) sensors favor analytes **<1 kDa**; incretins are 3–4 kDa peptides with limiting binding/dissociation kinetics; in-vivo E-AB stability of ~1 week is demonstrated **in blood vessels, not the gut lumen** (acid/enzymes/bile/food).
- *De-risked path:* serosal/mucosal **ISF** sensing (blood-adjacent) and/or a **<1 kDa surrogate** of enteroendocrine activity; staged gut-organ-on-chip → acute large-animal; ingestible piezo sensor provides motility ground-truth in parallel.
- *Framing:* labeled explicitly as high-risk/high-reward so it strengthens rather than jeopardizes the fundable core (Aims 1–2).

## Team & structure

| Role | Person | Contribution |
|---|---|---|
| MIT PI | Canan Dağdeviren | Conformable array, patch engineering, ML, ingestible platform |
| Harvard co-PI (GI) | Walter W. Chan (BWH GI Motility) | Aspiration-risk cohort, scintigraphy benchmark, motility expertise |
| Harvard co-PI (Endocrine) | Fatima Cody Stanford (MGH Weight Center/NORCH) | GLP-1 obesity cohort, PD/titration endpoints |
| Bridge/advisor | Giovanni Traverso (BWH/MGH + MIT) | Ingestible device–clinical translation, warm intro |

**Funding fit:** NIDDK (obesity/T2D/gastroparesis PD + safety) + NIBIB (device); MIT HEALS seed; Harvard NORCH pilot; GLP-1 manufacturers (PD/safety biomarker need). **Aim sequencing:** Aims 1–2 as the fundable safe core; Aim 3 as the reach aim — the canonical NIH high-reward pairing.

---

### Open items before submission
- Confirm co-PI availability/effort and current grant overlap (Chan P01; Stanford NORCH).
- Obtain/estimate real preliminary-data figures from the bladder and 2017 GI devices for the Approach section.
- Power calculations for Aim 2a/2b endpoints.
- IRB/large-animal (Aim 3) regulatory pathway sketch.
