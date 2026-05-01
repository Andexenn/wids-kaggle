# WiDS 2026: Advanced Roadmap to 0.97+

This roadmap bridges the gap between a student baseline and a Kaggle-winning architecture. By following these 10 steps, you will systematically "unlock" the performance found in the classic notebooks.

## The 10-Step Experiment Table

| Exp ID | Technical Goal | Config Changes | Technical "Why" | Est. Score |
| :--- | :--- | :--- | :--- | :--- |
| **001** | **Base GBSA** | Default | Establishes the distance-event correlation baseline. | 0.85 |
| **002** | **Feature Signal** | `USE_ADVANCED_FEATURES=True` | Log-dist and `is_near` reduce tree split variance. | 0.87 |
| **003** | **Variance Red.** | `SEEDS=[42, 123, 777, 2026, 99]` | Bagging 5 seeds stabilizes scores on only 221 training rows. | 0.88 |
| **004** | **72h Heuristic** | `P72_MODE="constant1"` | Heavy censoring at 72h makes 1.0 a safer bet for Brier score. | 0.90 |
| **005** | **Probability Shift**| `POWER_CAL_24=1.1` | Shifts P(24h) distribution to be more "decisive" (calibration). | 0.91 |
| **006** | **Model Diversity** | `USE_LGBM=True` | LGBM (Classification) catches "If", GBSA (Survival) catches "When". | 0.92 |
| **007** | **Censoring Bias** | `USE_IPCW=True` | Inverse Probability Weighting fixes bias from censored samples. | 0.94 |
| **008** | **5km Gate Logic** | `ZONE_GATE_5KM=True` | Near fires (<5km) almost always hit; trust survival timing more. | 0.95 |
| **009** | **Linear Signal** | `USE_COXPH=True` | CoxPH (Linear) generalizes better than trees for far-zone hits. | 0.96 |
| **010** | **Survival Fusion** | Everything above enabled | Combining all inductive biases minimizes overall error. | 0.97+ |

---

## 💻 How to Run Each Experiment

Go to the **"⚙️ Pro Experiment Configuration"** cell in `naive_wids_student.ipynb` and apply the settings below.

### Exp 004: The "Constant 1" Rule
```python
EXP_ID = "004"
P72_MODE = "constant1" # This sets all 72h hit probabilities to 100%
```

### Exp 007: IPCW Correction
```python
EXP_ID = "007"
USE_LGBM = True
USE_IPCW = True # Unlocks advanced weighting to handle censored data
```

### Exp 008: The Strategic 5km Gate
```python
EXP_ID = "008"
ZONE_GATE_5KM = True # Tells the code to trust GBSA timing for near fires
```

### Exp 010: The Winning Stack
```python
EXP_ID = "010"
USE_ADVANCED_FEATURES = True
SEEDS = [42, 123, 777, 2026, 99]
USE_LGBM = True
USE_IPCW = True
USE_COXPH = True
P72_MODE = "constant1"
POWER_CAL_24 = 1.1
ZONE_GATE_5KM = True
```

---

## 🎓 Pro Tips for Success
1.  **Trust OOF over LB:** Because the test set is small, your Local OOF Score is often more reliable than the Leaderboard.
2.  **Monotonicity is Mandatory:** The code automatically ensures `P12 <= P24 <= P48 <= P72`. Without this, your score would crash!
3.  **One Variable at a Time:** If you enable `LGBM` and `COXPH` at once and the score goes down, you won't know which model is the "noisy" one.
