# NUTR630 Notes Review — TODO

Pedagogical-structure and accessibility review of the MolecularNutrition teaching notes.

This file is **synced with the Notion database** [NUTR630 Notes Review 2026](https://www.notion.so/6b1d601c42df42f8b0314c1b29d2269a) and mapped to the [GitHub issue tracker](https://github.com/BridgesLab/MolecularNutrition/issues). Each row carries a stable `Item ID`; update both surfaces together.

_Last audit: 2026-05-06 against `tex/*.tex` (23 chapters, 53 `\includegraphics`, 5 with `\alttext`)._

## Pedagogy

- [ ] **PED-01 — Add Learning Objectives to `endocrine-handout`** _(Medium · [#7](https://github.com/BridgesLab/MolecularNutrition/issues/7))_
  - Only chapter without an objectives section; opens with "Key Terms and Concepts" instead.
  - Action: insert `\section{Learning Objectives}` after `\maketitle` (4–6 items covering insulin/glucagon signaling, counterregulatory hormones, T2DM, endocrine control of protein/lipid metabolism). Model on `metabolic-control-systems.tex`.
  - [Notion](https://www.notion.so/358711ec4bd98163a35ad96395af463e)

- [x] **PED-02 — Add Reflection Questions to `nitrogen-compounds`** _(High · [#8](https://github.com/BridgesLab/MolecularNutrition/issues/8), [#13](https://github.com/BridgesLab/MolecularNutrition/issues/13))_
  - Only chapter without a Reflection Questions section.
  - Action: 3–5 items at end of chapter, before bibliography. Mirror format from `protein-oxidation.tex`. Topics: GSH redox, creatine for high-intensity exercise, choline/one-carbon flux, neurotransmitter precursor competition.
  - **Done 2026-07-13** — 4 reflection questions added (acetaminophen/GSH/NAC, MASLD/PEMT/choline, vegan creatine, MAOI/tyramine).
  - [Notion](https://www.notion.so/358711ec4bd98185b2c6ef9b6e5a87ce)

- [x] **PED-03 — Add Protein/Nitrogen Unit Integration Questions** _(High · [#8](https://github.com/BridgesLab/MolecularNutrition/issues/8), [#13](https://github.com/BridgesLab/MolecularNutrition/issues/13))_
  - Carbs and Lipids each end with unit-level integration sets (in `gluconeogenesis.tex` and `lipid-transport.tex`); Protein/Nitrogen has none.
  - Action: add `\section{Protein and Nitrogen Unit Integration Questions}` to the last chapter (`nitrogen-compounds.tex`), 4–6 capstone scenarios spanning digestion → AA pool → synthesis vs. breakdown → urea cycle → NPN compounds. Consider whether a final cross-macronutrient capstone belongs here or as a stand-alone wrap chapter.
  - **Done 2026-07-13** — 6 capstone questions added spanning leucine-vs-tryptophan fate, urea cycle disorder + polyamines/NO/creatine, vegan homocysteine/choline/creatine, sarcopenic PPI patient, G6PD athlete, third-trimester pregnancy.
  - [Notion](https://www.notion.so/358711ec4bd981c193efc158b419cd81)

- [x] **PED-04 — Expand `nitrogen-compounds`: heme, polyamines, BH4, neurotransmitter biosynthesis** _(High · [#8](https://github.com/BridgesLab/MolecularNutrition/issues/8))_
  - Shortest chapter (110 lines, 7 sections). Currently covers GSH, carnitine, choline, creatine, and a one-line Neurotransmitter Synthesis section.
  - Missing classes: heme/porphyrins, polyamines (ornithine → putrescine → spermidine/spermine), BH4 cofactor, melanin, melatonin, histamine, GABA, full catecholamine + serotonin biosynthesis, NO from arginine.
  - Action: draft new subsections; add `\index{}` and `\nomenclature{}` entries; pair with figure work (PED-05).
  - **Done 2026-07-13** — chapter grew 111 → 216 lines. New sections: four-mode framework, BH4, full catecholamine chain (Tyr → DOPA → DA → NE → Epi), serotonin/melatonin, histamine, GABA, ACh, NO, heme/porphyrias/heme catabolism, polyamines, kynurenine → NAD⁺. Nomenclature 15 → 27, index entries substantially expanded. 4 citations added ([`longoCarnitineTransportFatty2016`](https://doi.org/10.1016/j.bbamcr.2016.01.023), [`wallaceUsualCholineIntakes2017`](https://doi.org/10.3390/nu9080839), [`puyPorphyrias2010`](https://doi.org/10.1016/S0140-6736(09)61925-5), [`covarrubiasNADMetabolismIts2021`](https://doi.org/10.1038/s41580-020-00313-x)). **Melanin moved to future work (PED-08).**
  - [Notion](https://www.notion.so/358711ec4bd9819590dac52a1f2da4c6)

- [ ] **PED-05 — Add figures to Protein/Nitrogen part (currently 0 across 5 chapters)** _(High · [#7](https://github.com/BridgesLab/MolecularNutrition/issues/7), New issue?)_
  - All 5 Part-4 chapters have zero `\includegraphics` calls.
  - Proposed first pass: AA classification + titration curve (`proteins-amino-acids-overview`); brush-border peptidase + PepT1/AA-transporter map (`protein-digestion`); ribosome / leucine-mTORC1 (`proteins-amino-acids-synthesis`); urea cycle + glucogenic vs. ketogenic AA fates + Cahill cycle (`protein-oxidation`); heme biosynthesis + polyamine pathway + catecholamine chain (`nitrogen-compounds`).
  - `tex/figures/cahill-cycle.pdf` and `tex/figures/asparagine-oxidation.pdf` already exist — wire them in before commissioning new artwork.
  - [Notion](https://www.notion.so/358711ec4bd981178a68eefc017d8258)

- [ ] **PED-06 — Expand figure coverage in Lipid part (most chapters 0–1 figures)** _(Medium · [#7](https://github.com/BridgesLab/MolecularNutrition/issues/7), New issue?)_
  - `lipid-synthesis` 0; `lipids-introduction`, `lipid-digestion`, `lipid-catabolism`, `lipid-transport` each 1.
  - Proposed: lipid-class structures, pancreatic lipase + bile-salt micelle, SREBP1c/ChREBP regulation, β-oxidation cycle + CPTI/II, lipoprotein composition wheel.
  - Reuse `Angptl4-PPARa.pdf` and `fatty-acid-oxidation.png` if not already wired in.
  - [Notion](https://www.notion.so/358711ec4bd981fab1cecc633e11aa45)

- [ ] **PED-07 — Standardize reflection-question count across chapters (3–5)** _(Low · [#13](https://github.com/BridgesLab/MolecularNutrition/issues/13))_
  - 21 chapters at 3 each; `carb-digestion` and `lipid-digestion` at 4; `microbiome` at 7; `nitrogen-compounds` at 4.
  - Action: decide between strict 3 baseline or 3–5 range; either trim `microbiome` or document the range in `CONTRIBUTING.md`.
  - [Notion](https://www.notion.so/358711ec4bd9812ab54be8da9fc9f058)

- [ ] **PED-08 — Add melanin biosynthesis to `nitrogen-compounds`** _(Low · [#8](https://github.com/BridgesLab/MolecularNutrition/issues/8))_
  - Not covered in the 2026-07-13 nitrogen-compounds rewrite; deferred as future minor addition.
  - Action: 2–3 sentence add in the catecholamines subsection covering tyrosine → tyrosinase → melanin, with a sidenote on albinism (loss-of-function tyrosinase / OCA1) as the classic clinical defect. Cross-link to iron availability if relevant.

- [ ] **PED-09 — Add celiac disease and NCGS to `digestive-tract-introduction`** _(High · 2027 cycle · New issue?)_
  - **Reason:** Reflection Question 7 already asks students to reason from "extensive villous atrophy" in untreated celiac disease to macronutrient malabsorption — but the chapter never introduces celiac disease, the HLA-DQ2/DQ8 risk architecture, or the mechanism by which villi flatten. The question is currently unsupported by the text it appears in. Separately, celiac/NCGS is the **only** substantial content in the Digestive Anatomy lecture deck (2026: slides 6–8) with no counterpart in either the chapter or videos 9/10, so ~7 minutes of a 70-minute class is spent introducing material students could have read beforehand. Moving it into the chapter both repairs RQ7 and frees class time for the GERD case study.
  - The chapter also defines **GALT** in §Structure of the Digestive Tract and lists it in Key Vocabulary, but nothing downstream ever uses it. Celiac is the natural payoff and would retire an orphaned term.
  - Action: add a `\subsection{Celiac disease and non-celiac gluten sensitivity}` under `\section{Pathologies Related to GI Structure and Function}`, alongside GERD and aspiration. Cover: gluten as environmental trigger, T-cell/IFN-\gamma mediated mucosal inflammation, villous atrophy → loss of brush-border enzymes and surface area, HLA-DQ2/DQ8 (necessary but not sufficient — ~40% carry, ~1% affected), serology + biopsy diagnosis, gluten-free treatment, and NCGS/wheat allergy as distinct entities. Add `\index{}` entries; consider `\nomenclature{}` for HLA, NCGS (see ACC-03).
  - Once landed, reduce the deck to a single in-class slide and reallocate the time.

- [ ] **PED-10 — Expand GERD section to support the in-class case study** _(High · 2027 cycle · New issue?)_
  - **Reason:** The Digestive Anatomy class runs a GERD case-study activity in which students interpret a real clinical presentation and write a dietary intervention with specific targets. The case includes an upper endoscopy result, esophageal pH monitoring, a BMI, an explicit "no Barrett's esophagus" finding, and OTC ibuprofen use. The current §GERD covers mechanism, risk factors and antacids well, but supports none of those: **Barrett's esophagus is never defined**, so students cannot interpret a negative finding for a term they have not met; no diagnostic modality is described; NSAIDs and mucosal injury are absent, so ibuprofen reads as a distractor when it is clinically relevant; the asthma–GERD association is absent; and the chapter's treatment paragraph omits meal timing and recumbency (the deck has "remain upright after a meal" but the chapter does not).
  - Two more specific gaps: (a) the risk-factor list does not distinguish **LES relaxants** (fat, chocolate, mint, alcohol, nicotine) from **direct mucosal irritants** (citrus, tomato, spicy foods) — that distinction is the actual reasoning the case demands; (b) the case prompt asks for "specific nutrition targets" but no source in the course supplies a number — no meal-size guidance, no fat-per-meal ceiling, no 3-hour pre-recumbency interval, no 5–10% weight-loss target. The rubric asks for quantities the material never provides.
  - Action: expand §GERD, or add `\subsection{Assessment and management of GERD}`. Cover: esophagitis → Barrett's metaplasia → adenocarcinoma progression; endoscopy and pH monitoring as the diagnostic workup; NSAID mucosal injury; the relaxant-vs-irritant distinction; the antacid / H\textsubscript{2}RA / PPI ladder (PPIs currently appear only in RQ5); and quantitative lifestyle targets. Add `\index{}` entries for Barrett's Esophagus and Proton Pump Inhibitors.

- [ ] **PED-11 — Name the pancreatic enzymes and firm up accessory-organ secretions** _(Medium · 2027 cycle · New issue?)_
  - **Reason:** Learning Objective 4 is "Understand the roles of digestive secretions from accessory organs," and Reflection Questions 2 and 4 ask students to explain the consequences of pancreatic malfunction and to name one role for each accessory organ acting on the small intestine. But **no pancreatic enzyme is named anywhere in the course** — not in the chapter (§Small Intestine says only "pancreatic juice contains digestive enzymes"), not in the lecture deck (slide 10's figure says "increases enzyme flow"), and not in videos 9 or 10. Students are assessed on an organ whose products they have no vocabulary for. The same paragraph asks a `\sidenote` check-in — "where are these enzymes coming from again?" — that the text has not equipped them to answer.
  - Action: in §Small Intestine, name pancreatic α-amylase, trypsin(ogen)/chymotrypsin(ogen), pancreatic lipase + colipase, and the nucleases; note zymogen activation via enterokinase as the mechanism protecting the pancreas from autodigestion. Optionally distinguish exocrine (acinar) from endocrine (islet) pancreas, which pays off later in the endocrine and T2DM chapters. Consider a short `\section{Accessory Organs}` consolidating salivary glands, pancreas, liver and gallbladder, currently scattered across §Digestive Tract Organs, §Oral Cavity and §Small Intestine.

## Scientific accuracy

Errors noticed on 2026-12-20 while correcting the lipid and protein chapters. Except where noted, these come from a read-through rather than a cited source, so check each against a reference before editing. Not yet mirrored to Notion.

- [ ] **SCI-01 — Correct where fatty acid synthesis happens in `lipid-synthesis`** _(High)_
  - §Fatty Acid Synthesis from Glucose and Ketogenic Amino Acids (line 169) says fatty acid biosynthesis occurs in the endoplasmic reticulum. *De novo* synthesis by ACC and fatty acid synthase is cytosolic; elongation and desaturation are in the ER.
  - Action: reword the opening sentence. The citrate shuttle argument that follows still works, because the cytosol is also separated from mitochondrial acetyl-CoA.

- [ ] **SCI-02 — Separate the two HMG-CoA pools in `lipid-synthesis`** _(High)_
  - §Cholesterol Synthesis (line 240) treats HMG-CoA as a single branch point between ketone bodies and cholesterol. Ketogenesis uses mitochondrial HMG-CoA (HMGCS2, HMG-CoA lyase); cholesterol synthesis uses cytosolic HMG-CoA (HMGCS1, HMGCR).
  - Action: add the compartments to the two-fates list, check the paragraph on reversible steps (line 252), and revise Reflection Question 3, which is built on a shared pool.

- [ ] **SCI-03 — Rename the "Isomerization" step of β-oxidation in `lipid-catabolism`** _(Medium)_
  - §Lipid Oxidation in the Mitochondria (line 136) calls the NADH-generating step an isomerization. It is two steps: hydration of the double bond, then oxidation of the resulting hydroxyl to a ketone. Only the second makes NADH.

- [ ] **SCI-04 — Check the claim that lactase declines without milk intake in `carb-digestion`** _(Medium)_
  - §Lactase Non-persistence (line 202) says lactase-persistent people who avoid milk steadily lose lactase, citing Gerbault 2011. Lactase expression is not thought to be induced by dietary lactose; symptoms on reintroduction are more likely from changes in the colonic microbiome.
  - Action: re-read Gerbault 2011 for what was intended, then correct or re-cite.

- [ ] **SCI-05 — Correct the cause of increased gluconeogenesis in `carb-digestion`** _(Medium)_
  - §Insulin Resistance and Diabetes (line 167) says the pancreas stimulates gluconeogenesis because it "thinks the cells are deprived of glucose". The main cause is hepatic insulin resistance: insulin no longer suppresses glucose production, with glucagon contributing.

- [ ] **SCI-06 — Remove ABCG5/8 from the SREBP2 figure** _(Medium)_
  - `tex/figures/srebp2-intestine` (`.ai`, `.pdf`, `.png`) lists ABCG5/8 as an SREBP2 target. The text and caption of `lipid-digestion` were corrected on 2026-12-20 to say LXR induces it ([Repa 2002](https://doi.org/10.1074/jbc.M109927200)), but the artwork still needs an Illustrator edit. Check any slides that reuse it.

- [ ] **SCI-07 — Check the ATP yield given for alanine in `lipids-introduction`** _(Low)_
  - Line 121 gives 8.5 ATP equivalents per alanine, which is 12.5 from pyruvate minus a full 4 ATP for urea. One urea carries two nitrogens, so the cost per alanine may be 2 ATP (10.5 net), before counting NADH from glutamate dehydrogenase. Make it agree with `protein-oxidation` and `gluconeogenesis`.

- [ ] **SCI-08 — Remove doubled words** _(Low)_
  - `endocrine-handout` line 147 ("the the"), `gluconeogenesis` line 201 ("that that"), `glycolysis` line 70 ("of of"), `lipid-catabolism` line 75 ("how how").

## Accessibility

- [ ] **ACC-01 — Add `\alttext` to 48 figures across 17 chapters** _(High · [#12](https://github.com/BridgesLab/MolecularNutrition/issues/12))_
  - Of 53 `\includegraphics` calls in `tex/*.tex`, only 5 have alt text (all in `microbiome`). `\alttext` is now defined in the master preamble — chapters just need to call it.
  - **2026-12-20:** 47 figures, 0 with alt text (the microbiome placeholders were removed). Works on the website since ACC-05; put `\alttext{...}` anywhere inside the `figure` or `marginfigure` environment. The PDF ignores it.
  - Per-chapter figure counts (figs / alt-text):
    - `gluconeogenesis` 9/0 — start here
    - `metabolic-control-systems` 6/0
    - `carb-structure` 6/0
    - `glycolysis` 5/0
    - `energy-balance` 4/0
    - `glycogen-metabolism` 4/0
    - `pentose-phosphate-pathway` 3/0
    - `endocrine-handout` 2/0
    - `digestive-tract-introduction` 2/0
    - `carb-digestion` 1/0
    - `tca-cycle` 1/0
    - `lipids-introduction` 1/0
    - `lipid-digestion` 1/0
    - `lipid-catabolism` 1/0
    - `lipid-transport` 1/0
  - Style guidance for alt text: describe the *information conveyed*, not the visual layout.
  - [Notion](https://www.notion.so/358711ec4bd98194b8e3cb25355d1b4a)

- [x] **ACC-02 — Replace 5 placeholder microbiome figures with real images** _(Medium · [#9](https://github.com/BridgesLab/MolecularNutrition/issues/9))_
  - Placeholders: `microbiome-body-sites`, `microbiome-phyla-composition`, `microbiome-16S-workflow`, `microbiome-life-course`, `microbiome-scfa-metabolism`. Alt text is already in place; only artwork is missing.
  - Verify CC-license compatibility for any imported figure before commit.
  - [Notion](https://www.notion.so/358711ec4bd9811fb208dea05595efbd)

- [ ] **ACC-03 — Add `\nomenclature` entries to `digestive-tract-introduction` (currently 0)** _(Medium · [#7](https://github.com/BridgesLab/MolecularNutrition/issues/7))_
  - 45 `\index` entries but 0 `\nomenclature` entries. Candidates: CCK, GIP, GLP-1, GLP-2, PYY, CFTR, MMC, ENS, CNS, ANS, ICC, IF, HCl, NaHCO3.
  - Verify against the bookwide List of Abbreviations to avoid duplicates.
  - [Notion](https://www.notion.so/358711ec4bd9811e97adc93638ee43ff)

- [ ] **ACC-04 — Beef up nomenclature/index in light chapters (`energy-balance`, `protein-digestion`, `proteins-amino-acids-overview`)** _(Low · [#7](https://github.com/BridgesLab/MolecularNutrition/issues/7))_
  - Counts (`\nomenclature` / `\index`): `energy-balance` 7/7, `protein-digestion` 2/11, `proteins-amino-acids-overview` 4/7. For comparison, `pentose-phosphate-pathway` (similar length) is 6/28; `lipid-transport` is 18/50.
  - Suggested abbreviations: RMR, TEF, PAL, NEAT, PYY (`energy-balance`); CCK, ZG, PepT1, NHE3 (`protein-digestion`); BCAA, EAA, NEAA, AA, pI (`proteins-amino-acids-overview`).
  - [Notion](https://www.notion.so/358711ec4bd98159bda7d5cf87e0ff61)

- [x] **ACC-05 — Fix `\alttext` so it reaches the HTML from inside figures** _(High · blocks ACC-01 · [#12](https://github.com/BridgesLab/MolecularNutrition/issues/12))_
  - Found 2026-12-20: pandoc expands `\alttext{...}` to `@@alttext:...@@` before the filter runs, but the filter only searched for the literal `\alttext{`, so alt text inside figures was dropped. For `figure` environments it could also have been carried over to the next image.
  - **Done 2026-12-20** in `scripts/tufte_filter.py`: alt text is now resolved within each figure. Tested with pandoc 3.7 by giving all 47 figures a unique `\alttext`: every one landed on the right image, whether written before the image, after it, or after the caption. LaTeX in alt text (`$\beta$`, `\%`, `\textit{}`) is turned into plain text.
  - PDFs will not carry alt text: the LaTeX Project lists `tufte-handout` and `tufte-book` as [not supported for tagging](https://latex3.github.io/tagging-project/tagging-status/).

- [x] **ACC-06 — Remove stray text from margin tables in the HTML** _(Low)_
  - Found 2026-12-20: margin tables showed leftover column codes ("ll@"), LaTeX comments, `\multicolumn` arguments, and the text of `\index`/`\nomenclature` entries (e.g. "TPPTPPThiamine Pyrophosphate…").
  - **Done 2026-12-20** in `scripts/tufte_filter.py`. A full-site comparison showed only removals of that leaked text, in 8 chapters, with no other changes.

## Notes confirmed clean

- Tufte HTML macro bridge (`\ifdefined\htmlversion` + `\def\newthought` / `\marginnote` / `\sidenote`) is present in **all 23 chapters**.
- Every chapter except `endocrine-handout` (PED-01) and `nitrogen-compounds` (PED-02) has both a Learning Objectives section and a Reflection Questions section.
- Reflection-question coverage is essentially complete (issue [#13](https://github.com/BridgesLab/MolecularNutrition/issues/13)) modulo PED-02 / PED-07.
- Index/abbreviation work from issues [#10](https://github.com/BridgesLab/MolecularNutrition/issues/10) and [#11](https://github.com/BridgesLab/MolecularNutrition/issues/11) is mostly landed; ACC-03 / ACC-04 are residual gaps.

## Out of scope for this audit

The following review dimensions were **not** part of this pass; flag separately if you want to tackle them:

- **Content currency** — re-verifying citations and updating any dated science (e.g., GLP-1 era treatments, microbiome consensus, ApoB-vs-LDL framing).
- **Build/infra hygiene** — committed binary `.pdf`/`.aux`/`.log` artifacts at the repo root and inside `tex/`, dead `tstex_modules/`, missing CI triggers on `scripts/`, `.gitignore` tightening.
