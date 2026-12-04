# PROTAC targeted protein degradation: heterobifunctional degraders recruiting E3 ubiquitin ligases to destroy disease-causing proteins

- Date (Asia/Shanghai): 2026-12-05 05:10
- Field: Chemistry (chemical biology / medicinal chemistry)
- Status: Open — formal statement, NOT proved (open conjecture, formal statement only, proof not completed)

## 1. Background

A PROTAC (PROteolysis TArgeting Chimera) is a heterobifunctional molecule: one ligand binds the target protein, another ligand binds an E3 ubiquitin ligase (such as CRBN or VHL), and a linker bridges the two. The molecule brings the target protein and the E3 enzyme into proximity, induces ubiquitination of the target, and the ubiquitinated protein is then recognized and degraded by the proteasome.

Unlike conventional occupancy-driven small-molecule inhibitors, a PROTAC does not need to occupy the target active site continuously. After one degradation cycle the degrader can be released and enter another cycle, acting in a sub-stoichiometric, catalytic manner. This approach shifts drug intervention from inhibiting protein function to removing the protein itself, opening a route to targets that are hard to engage with traditional inhibitors, such as scaffold proteins, adaptor proteins and transcription factors, often called undruggable targets.

## 2. Open problem (open goal)

This repository records the direction as an open conjecture rather than a completed proof:

- Design a heterobifunctional molecule that binds both a target protein and a specific E3 ubiquitin ligase inside the cell, forming a stable ternary complex.
- Under the proximity effect, promote ubiquitination at defined lysine sites on the target, followed by selective proteasomal degradation.
- Extend the degradation mechanism to more disease-relevant proteins while retaining target selectivity and drug-likeness (molecular weight, pharmacokinetics, tissue exposure).

The formal statement is in `Topic.lean`: `candidateStatement` is the open goal, and `theorem candidate` uses `sorry` as a placeholder; this does not represent a completed proof.

## 3. Key milestones and verified facts

- In 2001, Sakamoto, Kim, Kumagai, Mercurio, Crews and Deshaies published the first proof-of-concept paper in PNAS (PNAS 98(15): 8554–8559, DOI 10.1073/pnas.141230798). The first molecule, Protac-1, covalently bound methionine aminopeptidase 2 (MetAP-2) through ovalicin and recruited the SCFβ-TRCP E3 complex through an IκBα phosphopeptide; MetAP-2 ubiquitination and degradation were shown in Xenopus egg extracts. The work was carried out by the teams of Craig M. Crews (Yale University) and Raymond J. Deshaies (California Institute of Technology).
- In 2004, the Crews team developed a VHL-based PROTAC using dihydrotestosterone (DHT) together with a partial HIF1α peptide carrying a poly-D-arginine tag, targeting the androgen receptor (AR) for degradation.
- In 2008, Schneekloth and colleagues developed the first PROTAC recruiting MDM2 through a small-molecule ligand (a Nutlin derivative).
- Between 2010 and 2014, high-affinity, drug-like small-molecule ligands for the CRBN and VHL E3 ligases were identified, and their binding modes were resolved at atomic resolution by crystallography, laying the basis for fully small-molecule PROTACs.
- In 2015, the first CRBN-recruiting PROTAC (dBET1, Winter et al., Science 348: 1376–1381) and the first fully small-molecule VHL-recruiting PROTAC (Bondeson et al., Nat Chem Biol 11: 611–617) were reported.
- In 2013, Crews co-founded Arvinas to move PROTACs from tool molecules toward clinical translation.
- In 2019, ARV-110 became the first rationally designed heterobifunctional PROTAC to enter clinical trials, targeting the androgen receptor and recruiting CRBN.
- On 1 May 2026, the U.S. FDA approved VEPPANU (vepdegestrant, code ARV-471), the first approved PROTAC drug. It is an oral estrogen receptor (ER) degrader for adults with ER-positive/HER2-negative, ESR1-mutated advanced or metastatic breast cancer detected by an FDA-authorized test, after progression on at least one line of endocrine therapy. It was developed by Arvinas in collaboration with Pfizer, with Guardant360 CDx as the companion diagnostic.

Note: the dates, people, institutions, papers and regulatory conclusions above are taken from the public literature and company announcements listed below. This repository found no record of a Lasker Award, Breakthrough Prize or Citation Laureate specifically awarded to this direction, so no such prize attribution is made.

## 4. Expected contributions and applications

- Oncology targeted therapy: preclinical and clinical exploration has covered targets including AR, ER, BRD4, BTK and BCR-ABL.
- Target expansion: degradation strategies for transcription factors, scaffold/adaptor proteins and protein-protein interaction interfaces that are difficult to address with traditional inhibitors.
- Other areas: research extending toward neurodegenerative disease and antiviral applications is ongoing.
- Chemistry and process points: dual-ligand and linker design; E3 ligase ligand selection; ternary-complex formation kinetics; molecular weight, solubility and oral bioavailability; linker metabolism and off-target degradation control.

## 5. Limitations and risks

- Large molecular size and structural complexity make drug-likeness, pharmacokinetics and tissue penetration ongoing engineering challenges.
- Oral exposure, metabolic stability and long-term safety data are still accumulating; some targets carry E3-dependence and off-target degradation risks.
- The approved label is narrow: vepdegestrant is limited to the specific breast-cancer population with a confirmed ESR1 mutation, and does not apply to all ER-positive/HER2-negative breast cancer.
- Not every disease-relevant protein is suitable for degradation; efficacy, reversibility and safety of a degradation strategy must be validated target by target.

## 6. References

- Sakamoto KM et al., Protacs: Chimeric molecules that target proteins to the Skp1–Cullin–F box complex for ubiquitination and degradation, PNAS 98(15): 8554–8559 (2001): https://www.pnas.org/doi/10.1073/pnas.141230798
- PROTAC targeted protein degraders: the past is prologue, Nature Reviews Drug Discovery (2022): https://www.nature.com/articles/s41573-021-00371-6
- Targeted protein degradation: advances in drug discovery and clinical practice, Signal Transduction and Targeted Therapy (2024): https://www.nature.com/articles/s41392-024-02004-x
- Advancing targeted protein degradation for cancer therapy, Nature Reviews Cancer (2021): https://www.nature.com/articles/s41568-021-00365-x
- Arvinas announcement: FDA approval of VEPPANU (vepdegestrant), 2026-05-01: https://ir.arvinas.com/news-releases/news-release-details/arvinas-announces-fda-approval-veppanu-vepdegestrant-treatment
- First FDA-approved PROTAC: Vepdegestrant moves targeted protein degradation into oncology practice, The Innovation Drug Discovery (2026): https://www.the-innovation.org/data/article/drugdiscovery/preview/pdf/TIDD-2026-0140.pdf
- Context matters: E3 ligase–ligand pairing strategies for optimized PROTAC performance, Protein & Cell (2025): https://academic.oup.com/proteincell/article/17/5/384/8376351

## 7. Repository structure

- `README.md`: Chinese abstract (this file's counterpart).
- `README.en.md`: English version, aligned section by section with the Chinese file.
- `Topic.lean`: Lean 4 open-proposition stub (namespace `NobelDaily`).
- `lakefile.toml`: Lake project configuration, library name `NobelDaily`.
- `lean-toolchain`: pinned Lean 4 toolchain version.
- `.gitignore`: ignores build artifacts and manifest files.
- `CHANGELOG.md`: version changelog (bilingual).

## 8. Honesty boundary

- The Nobel-track framing is a topic selection based on public research visibility, influence and existing milestones (papers, experiments, clinical and regulatory progress). It does not constitute a Nobel Prize prediction, nor does this repository claim an original research result.
- This repository is a literature-based overview of a public field; priority and parallel publication are not ranked or adjudicated, and no living scholar is listed as a certain laureate.
- The cloud runtime does not install the Lean toolchain or the Mathlib cache, so a passing `lake build` is not guaranteed; `sorry` marks an open goal only and does not mean a proof is complete.
- This repository does not store or commit any credentials, tokens or passwords.

## 9. License

The content of this repository is released under the Apache-2.0 license.
