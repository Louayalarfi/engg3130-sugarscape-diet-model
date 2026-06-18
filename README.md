# Modeling Diets Using a Sugarscape Model

> **What is the best macronutrient distribution for weight loss?**
> An agent-based simulation built for **ENGG\*3130 — Modelling Complex Systems** (University of Guelph).

## Overview

This project uses an agent-based **Sugarscape** model to study how the split between
**protein, carbohydrates, and fats** affects fat-loss outcomes in adult males. Agents move
across a 50×50 nutrient grid, eat the macronutrients they find, burn energy based on realistic
metabolic values, and are scored by how close they get to a target body-fat percentage of **15.5%**.

Over many time steps the population self-organizes (a kind of natural selection) toward a
consistent macronutrient ratio — letting us read off an "optimal" diet from the survivors.

## Key result

The best-performing agents converge on a macronutrient split of approximately:

| Macronutrient | Share |
|---|---|
| Protein | ~40% |
| Carbohydrates | ~39% |
| Fats | ~21% |

This falls within the range recommended by mainstream nutritional science, which suggests the
simple model captures something real about balanced dieting.

## The model in brief

- **Grid:** 50×50, with randomly distributed nutrient patches that regenerate over time.
- **Metabolism:** Basal Metabolic Rate via the Harris–Benedict equation; caloric values of
  4 kcal/g (protein, carbs) and 9 kcal/g (fat); weight change from a caloric deficit at 7716.18 kcal/kg.
- **Movement:** energy from carbs and fats sets a 1–5 cell movement range each step.
- **Scoring:** `score = 1 / |body_fat − 0.155|`, rewarding agents nearest the 15.5% target.
- **Survival:** agents die from starvation, obesity, or insufficient body mass.

Full methodology, figures, and references are in [`Report.pdf`](Report.pdf).

## Running it

```bash
# 1. Create the environment
conda env create -f environment.yml

# 2. Activate it
conda activate final-project

# 3. Launch JupyterLab and open project.ipynb
jupyter lab
```

> **Note:** the simulation is stochastic and does **not** set a random seed, so each run
> produces slightly different numbers (all converging on the same ~40/39/21 conclusion).
> Add `random.seed(...)` and `np.random.seed(...)` at the top if you want exact reproducibility.

## Files

| File | Description |
|---|---|
| `project.ipynb` | The full simulation, plots, and analysis |
| `environment.yml` | Conda environment specification |
| `Report.pdf` | Formal write-up: methodology, results, and references |

## Authors

Evan Rutten · Liam Jewer · **Lauai Alerfi** · Yaman Alchach
School of Engineering, University of Guelph — April 2025
