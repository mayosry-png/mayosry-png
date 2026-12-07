# Mahmoud Yosry

Machine learning for construction and materials testing. I build end-to-end data projects around the questions a contracting company actually asks: what will this mix deliver, where did the batch drift, and what should we change next time.

---

## Featured project

### [Concrete Compressive Strength Prediction](https://github.com/mayosry-png/concrete-strength-prediction)

Concrete only proves its strength at 28 days, long after it is in the formwork. This project estimates 28-day strength from the mix design, so a quality-control engineer can rank candidate mixes before casting and flag a batch whose measured result sits far from what that mix should have delivered.

- Real laboratory data: the UCI Concrete Compressive Strength dataset (Yeh), 1005 records across 428 distinct mix designs.
- Validated on **unseen mix designs**, not on random rows: **RMSE 5.43 MPa, R² 0.908** (average strength in the data is 35.3 MPa).
- Six models compared, from a mean baseline to gradient boosting, with model selection inside `GroupKFold` cross-validation so the test set never picked the winner.
- The honest part is the validation: the same model scores 4.30 MPa on a naive random split and 5.43 MPa on new mixes. That gap is the leak, and the README reports both numbers side by side.

`Python` · `scikit-learn` · `pandas` · `Jupyter` · `pytest`

More projects on construction data are in the works.

---

## How I work

- **Validation that survives contact with reality.** Grouped splits, no leakage, and the optimistic number reported next to the honest one.
- **Numbers you can trace.** Every figure in a README comes from a script in the repo and a file in `reports/`.
- **Engineering context first.** A model is only useful if it answers a question someone on site is already asking.

## Toolbox

Python · pandas · NumPy · scikit-learn · matplotlib · Jupyter · Git · pytest

## Get in touch

Email: [ma.yosry@gmail.com](mailto:ma.yosry@gmail.com)
