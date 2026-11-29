# Risk Composition Analysis (RCA): Separating Modifiable from Structural Injury Risk in University Football Players

Official implementation, dataset audit, and 50-fold reproducible results for the IEEE conference paper:  
**"Risk Composition Analysis: Separating Modifiable from Structural Injury Risk for Targeted Triage in University Football Players"**

## Overview
Conventional sports injury prediction models compress distinct risk drivers into a single scalar probability score. **Risk Composition Analysis (RCA)** uses standardized **Linear Discriminant Analysis (LDA)** to decompose each player's held-out (out-of-fold) injury log-odds into:
- **Structural Risk ($\text{SR}$):** Fixed history, playing position, and body metrics ($\text{SR} \le 0$ protective vs. $\text{SR} > 0$ structural burden).
- **Modifiable Risk ($\text{MR} = \text{MR}_{\text{phys}} + \text{MR}_{\text{life}}$):** Neuromuscular conditioning and physical workload ($\text{MR}_{\text{phys}}$) alongside actionable lifestyle habits ($\text{MR}_{\text{life}}$).

## Key Experimental Results (10-Fold × 5-Seed CV, $N = 800$)
- **Model Performance & Calibration:** Across 50 evaluation folds ($10 \text{ folds} \times 5 \text{ seeds}$: `42, 100, 2024, 2025, 2026`), LDA achieved **95.55 ± 2.11% accuracy**, **0.9554 ± 0.0210 F1-score**, **0.9908 ± 0.0063 ROC-AUC**, **95.35% sensitivity**, **95.75% specificity**, and the lowest **Brier score (0.0359 ± 0.0138)** among all six benchmarked classifiers (Holm-adjusted corrected resampled $t$-tests $p_{\text{corr}} \le 0.0228$).
- **High-Risk Phenotypes ($p \ge 0.70$):**
  - **Type A (Modifiable-Dominant, $\text{SR} \le 0.0$):** $40.7 \pm 0.9\%$ ($n = 153.6 \pm 2.9$, mean $\text{SR} = -0.59$, drops to $17.9 \pm 0.9\%$ post-lifestyle intervention).
  - **Type B (Mixed-Origin, $0.0 < \text{SR} \le 1.0$):** $33.4 \pm 0.8\%$ ($n = 126.0 \pm 3.5$, mean $\text{SR} = 0.47$, drops to $24.8 \pm 0.7\%$ post-lifestyle intervention).
  - **Type C (Structural-Dominant, $\text{SR} > 1.0$):** $25.9 \pm 0.5\%$ ($n = 97.8 \pm 1.9$, mean $\text{SR} = 1.85$, remains at $38.1 \pm 0.4\%$ medium risk with $42.9\%$ above $0.35$, indicating the need for concurrent match-load management).
- **100-Slot Triage Simulation:** Ranking high-risk athletes by baseline lifestyle burden ($\text{MR}_{\text{life}}$, Strategy Y) prevents **52.92 ± 0.57** expected injuries ($\text{NNT} = 1.89$) versus **27.58 ± 0.61** ($\text{NNT} = 3.63$) under overall risk ranking (Strategy X)—a **1.92× gain** in preventive yield (vs. **97.13 ± 0.05** under oracle Strategy Z).

## Repository Contents
- `football_players_injury.ipynb` — Complete Google Colab pipeline and saved outputs (collinearity/VIF audit, 50-fold benchmark, RCA decomposition, counterfactual intervention, and 100-slot triage).
- `final.csv` — University football injury dataset ($800$ athletes, $22$ raw columns, $18$ non-collinear predictors with max $\text{VIF} = 1.54$).
- `Table1_Baseline_Comparison.csv`, `Table1B_LDA_Confusion_Matrix.csv`, `Table2_RCA_Cohort_Breakdown.csv`, `Table3_Intervention_Effects.csv`, `Table3B_Triage_Allocation.csv`, `LDA_Standardized_Coefficients.csv` — Summary tables matching the manuscript.
- `reproducibility_config.json` — Random seeds, feature partitions, and experiment configuration.
- `Fig1_Calibration_Curve.png`, `Fig2_RCA_Decomposition.png`, `Fig3_Intervention_Effect_By_Type.png`, `Fig4_Risk_vs_Opportunity_Scatter.png` — High-resolution (300 DPI) result figures.
- `requirements.txt` — Python dependencies.

## Usage
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
