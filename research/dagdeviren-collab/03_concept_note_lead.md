# Concept Note — GastroGauge: an ambulatory gastric-motility wearable for the GLP-1 era

**One-liner:** Repurpose Prof. Dagdeviren's conformable piezoelectric
gastric-motility sensor into a wireless, ambulatory readout of gastric
emptying/motility that personalizes incretin (GLP-1 / GIP-GLP-1) therapy —
cutting GI intolerance, guiding titration, and flagging gastroparesis and
aspiration risk.

**Team (MIT × Harvard):** Dagdeviren (MIT Media Lab — device) · Traverso
(MGH/Brigham/HMS — ingestible + endocrine translation; her 2017 co-author) ·
Endocrine/obesity clinical arm (Joslin / MGH Weight Center) · us (GI +
endocrinology clinical lead, study design).

---

## 1. The problem (why now)
- GLP-1 / dual-incretin agonists are the defining metabolic therapy of the
  decade. A large share of patients **discontinue or under-dose because of GI
  side effects** (nausea, vomiting, early satiety) — all downstream of
  **delayed gastric emptying**, the drugs' own mechanism.
- Clinicians titrate **blind**: there is no objective, ambulatory measure of how
  much a given patient's stomach has slowed. Gastric emptying scintigraphy is a
  one-off, radiation-bearing, in-clinic snapshot.
- Two hard safety edges are surfacing: drug-induced **gastroparesis**, and
  **retained gastric contents → aspiration risk under anesthesia/endoscopy**
  (active guideline debate right now).

## 2. The insight
Gastric emptying is fundamentally a **mechanical** phenomenon — wall motility and
tone. **Mechanical motility is exactly the signal Dagdeviren's conformable
piezoelectric platform decodes** (2017 PZT gastric sensor; her 2025 "tissue
biomechanics" thesis). The one lab in the world whose core capability is
mechanical-biomechanics decoding is pointed straight at the missing biomarker of
the GLP-1 era.

## 3. What we build
- **Device:** wireless successor to the 2017 ingestible/gastric-adherent piezo
  sensor (the 2017 device needed external cables; energy harvesting + wireless
  telemetry was the stated next step — this program delivers it). Fallback /
  parallel form factor: a **conformable epigastric skin patch** (piezo +
  optionally her ultrasound) for a fully non-invasive version.
- **Signal:** continuous motility index / emptying dynamics; food-vs-liquid
  discrimination (already demonstrated in pigs).
- **Output:** a per-patient "emptying curve" that tracks with symptom burden and
  dose.

## 4. Clinical program
1. **Validation:** device motility index vs gastric-emptying scintigraphy /
   breath test, on and off incretin therapy.
2. **Correlation:** motility signal vs patient-reported GI symptom severity and
   vs dose-escalation tolerability.
3. **Intervention (later):** motility-guided ("smart") titration vs standard
   fixed escalation — endpoint: fewer GI AEs / discontinuations at equal weight
   loss. Plus a safety sub-study: predicting retained gastric contents
   pre-procedure.

## 5. Why each partner says yes
- **Dagdeviren:** flagship translational showcase for her biomechanics thesis;
  fits her HEALS + NIH + industry funding pattern; a *program*, not a one-off.
- **Traverso:** direct extension of his ingestible/endocrine work (he already
  argues GI devices can modulate hormones "without new drugs"); warm prior
  collaboration.
- **Endocrine/obesity clinicians + us:** the objective titration tool the field
  is missing; large, motivated patient population.
- **Industry (incretin makers):** a companion device that reduces
  discontinuation directly protects revenue and label.

## 6. Funding vehicles
MIT HEALS Innovator Grant (fast seed) → NIH **NIDDK** R01 → industry-sponsored
device/companion study. GI-focused foundations (Helmsley) for the IBD/motility
adjacencies.

## 7. Risks & mitigations
| Risk | Mitigation |
|---|---|
| Wireless/energy-harvesting maturity of ingestible | Parallel non-invasive epigastric patch form factor de-risks the human path |
| Motility index ≠ validated emptying | Head-to-head vs scintigraphy in Aim 1 before any titration claim |
| Regulatory (ingestible active device) | Start with short-dwell + patch; lean on Traverso's ingestible regulatory experience |
| Traverso overlap | Framed as his endocrine-readout + her mechanical-sensing = additive, not competitive |

## 8. The ask (first meeting)
A 30-min conversation to co-scope Aim 1 (device form factor + validation study),
and to confirm Traverso + an endocrine clinical site. Deliverable from us: this
note + study-design draft + candidate patient cohort.

---
### Companion pipeline (mention, don't lead with)
- **#5 Mechano-chemical gut-hormone capsule** (piezo motility + PillTrek-class
  electrochemistry) — the deeper-science R01.
- **#3 Wearable ultrasound for MASH** — second translational track.
- **#4 Muscle-preservation-during-GLP-1** — our differentiated myostatin bet.
