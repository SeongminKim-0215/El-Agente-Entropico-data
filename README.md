# Data for "El Agente Entrópico: Agentic Design of Likely Synthesizable High-Entropy Materials"

This repository holds the data behind the figures and tables of the paper: benchmark prompts and judged results,
generated designs with their synthesizability scores, special quasirandom structures (SQS) and relaxed
structures, energies from machine-learning interatomic potentials (MLIPs) and DFT, and the results of the two
case studies.

Structures are stored as zip archives (`structures.zip`, `sqs.zip`, `relaxed.zip`) next to the tables that refer to
them. Files are CIF or extended XYZ. Energies are in eV, elastic constants in GPa, strengths in MPa, compositions in
atomic percent unless a column name says otherwise.

## Contents

| Folder | What it contains | Used in |
|---|---|---|
| `agent_runs/` | The two example requests (five runs each) and the target-property run: prompt, request file, workflow output and structures | Fig. 2a,b; Supplementary Tables 1–3; Supplementary Notes 1, 2 |
| `benchmark/` | Eight task prompts and, for the 160 runs (80 with El Agente Entrópico, 80 with the coding-only agent), the table each run delivered, the structures it built and the automatic judgement. `prompt_wording/` repeats the eight tasks with four rewordings of every prompt (96 runs) and `other_llms/` with three other LLMs driving the agent (72 runs) | Fig. 2c; Supplementary Tables 4–6 |
| `designs/` | 4,000 HEA designs and 4,000 HEO designs with scores and descriptors; statistics of the HEO templates and substitutions; element frequencies and element counts of reported materials and designs; scores of all equimolar five-element alloys of the 15 default metals and element-pair statistics | Fig. 4b,d,e; Supplementary Tables 10, 11; Supplementary Figs 2, 3 |
| `synthesizability_tests/` | Fractions predicted synthesizable for each model and test set; ranking of chemical families removed from training; tests of the score threshold, the ensemble size and larger random pools; time split | Fig. 3; Supplementary Tables 7–9; Supplementary Fig. 1 |
| `llm_baseline/` | Prompts, raw replies and parsed designs of five LLMs used without tools, with the validity and novelty checks | Fig. 4a; Supplementary Table 12 |
| `mixing_enthalpy/` | SQS, relaxed structures and mixing enthalpies of 120 alloys with MACE-OMAT and UMA-OMAT | Fig. 4c; Supplementary Table 16 |
| `catalysis/` | The 3,000 Pt-lean designs with scores and valence electron concentration (VEC); surface energies, Wulff area fractions, adsorption energies and slab structures of the five top-scored designs with VEC ≥ 8, IrPdPtRhRu and Pt with MACE-OC20, and of the alloys of Fig. 5 with UMA-OC25 | Fig. 5; Supplementary Tables 13, 17 |
| `dft/adsorption_and_mixing/` | GPAW (PBE) energies of the adsorption and mixing-enthalpy structures and the MLIP energies of the same structures | Supplementary Fig. 4; Supplementary Tables 14, 15 |
| `dft/elastic_constants/` | Strained SQS of R1 and VNbMoTaW with MACE-OMAT and PBE stresses; BCC element cells for the atomic volumes | Supplementary Table 20 |
| `refractory_alloys/screen_3000/` | 3,000 refractory designs: scores, elastic constants, density, yield strength, SQS and relaxed structures | Fig. 6b,c |
| `refractory_alloys/references_and_best/` | Reference alloys and the five best designs with MACE-OMAT and UMA-OMAT | Supplementary Fig. 5; Supplementary Tables 18, 19 |
| `refractory_alloys/bayesian_optimization/` | Retrospective test on the 3,000 designs; the search over 3,452 designs (request, history, result), the evaluation of all 3,452 designs and the search repeated from 20 random starts, also with other optimization settings | Fig. 6a,c,d; Supplementary Fig. 6 |
| `refractory_alloys/sqs_seeds/` | Yield strength of the references and R1–R3 for five SQS seeds | Supplementary Section E.1 |
| `environment/` | Package list of the software container used for all calculations | Methods |

## Notes on individual files

- **`benchmark/judgement.csv`**: one row per run with the outcome of every check (deliverable, number of
  compositions, constraints, scores, structures) and the overall success.
- **`benchmark/prompt_wording/<wording>/`, `benchmark/other_llms/<model>/`**: prompts, delivered tables, structures and
  judgement in the same layout as `benchmark/`; `summary.json` gives the numbers of Supplementary Table 6.
- **`designs/hea_designs_4000.csv`, `designs/heo_designs_4000.csv`**: one row per design with the synthesizability
  score (mean over the 100 classifiers) and the descriptors used in the paper. The first 3,000 rows of the HEO file
  are the 3,000 designs of Supplementary Tables 10 and 11 and Supplementary Fig. 2.
- **`designs/element_frequencies.csv`, `designs/element_count_distributions.csv`**: fraction of compositions that
  contain each element, and number of elements (HEA) or cations (HEO) per composition, for reported materials, all
  designs and designs with a score of at least 0.5.
- **`designs/equimolar_five_element_alloys.csv`, `designs/element_pairs.csv`**: synthesizability scores of the
  3,003 equimolar five-element alloys of the 15 default metals, and for each of the 105 element pairs the mean
  score of the alloys that contain both elements, the pair term (this mean minus the mean scores of the alloys
  that contain each element plus the mean of all alloys), the same term from the 5,005 six-element alloys, the
  Miedema binary mixing enthalpy and the radius difference (Supplementary Fig. 3).
- **`synthesizability_tests/threshold_ensemble_random_test.json`**: fractions predicted synthesizable against the
  score threshold and the number of classifiers, and for five random pools of 5,000 compositions per class.
- **`synthesizability_tests/time_split/`**: sizes of the time splits (`splits.json`) and the results of the
  ensembles retrained on the earlier positives (`results.json`; the paper reports `hea_2022` and `heo_2023`).
- **`mixing_enthalpy/*/results.csv`**: `group` is `high` (40 top-scored designs), `low` (40 bottom-scored designs)
  or `reported` (40 reported HEAs); `h_mix_mev` is the mixing enthalpy in meV per atom.
- **`catalysis/*/<alloy>/adsorption.jsonl`**: one line per adsorption calculation with facet, adsorbate, site and
  energies; `catalysis_summary.json` holds surface energies, Wulff fractions and the Wulff-weighted site fractions.
  `wulff_her_active_fraction` is the Wulff-weighted fraction of H sites with |ΔG_H*| at most
  `Pt111_median_abs_dG_H`, the absolute median ΔG_H* on Pt(111) with the same model (0.10 eV for MACE-OC20,
  0.30 eV for UMA-OC25; Fig. 5e and Supplementary Table 17). `wulff_oh_window_fraction` is the Wulff-weighted
  fraction of OH sites with ΔG_OH* up to 0.2 eV above `Pt111_best_dG_OH`, the lowest ΔG_OH* on Pt(111).
  `element_effects` pools designs A–C and IrPdPtRhRu.
- **`catalysis/pt_lean_designs_3000.csv`**: the 3,000 Pt-lean designs (5–20 at.% Pt, at most six elements,
  random seed 5) with their scores and VEC (s and d electrons for transition metals, s and p electrons for Al).
  `computed_as` names the folders of the five top-scored designs with VEC ≥ 8: `design_rank1`
  (Co26Cr6Fe24Mn14Ni22Pt8), `design_rank2` (Co26Cr20Fe20Ni20Pt6Ti8) and `design_A`–`design_C` (ranks 3–5,
  shown in Fig. 5).
  In `adsorption.jsonl`, `status` is `ok` or, for three OH* calculations of `design_rank2`, `dissociated`
  (the O–H bond broke during relaxation); only `ok` calculations enter `catalysis_summary.json`.
- **`refractory_alloys/screen_3000/results_mace_omat.csv`**: `sigma_<T>K` is the yield strength (MPa) at temperature
  `T` from the reduced Maresca–Curtin theory; `C11`, `C12`, `C44` are the cubic-averaged elastic constants (GPa).
- **`refractory_alloys/bayesian_optimization/search_3452_designs/all_designs_evaluated.csv`**: every design of the
  score-constrained pool with its score, elastic constants and yield strength at 1,273 K.

## License

The data in this repository are released under the Creative Commons Attribution 4.0 International license
(CC BY 4.0, see `LICENSE`). Please cite the paper when you use them.
