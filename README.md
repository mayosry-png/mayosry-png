# Mahmoud Yosry

**PhD, Lean Six Sigma Black Belt, TOGAF 10 Foundation, ISO Lead Auditor**

Statistical quality control is my field: a PhD in it, ten years of quality assurance behind
it, and now business process work at an engineering firm. The question I keep coming back to
is the same one, whether the product is confectionery, cosmetics or concrete: what will this
batch actually deliver, and how sure are we?

Machine learning is how I answer it when there are too many variables for a control chart.
The project below is that work applied to construction materials and site quality data.

---

## Background

**Business Process Section Head**, SQUARE Engineering Firm, Cairo, since October 2023.
Governance, risk management, compliance and process improvement: policies, procedures, RACI
and SIPOC matrices, authority matrices, business architecture reviews, and compliance audits
against ISO 9001:2015, ISO 14001:2015 and ISO 45001:2018.

**PhD, Statistical Quality Control and Quality Assurance**, Cairo University, 2018-2021,
with an M.Sc. and a professional diploma in the same field. Before that, ten years in quality
assurance, including QA Manager at El Rashidi El Mizan Confectionery Factories (2016-2023)
and Senior QA at EVA Cosmetics.

**Credentials:** Lean Six Sigma Black Belt (Kennesaw State University), TOGAF 10 Foundation,
FSSC 22000 / ISO 22000 Lead Auditor (CQI/IRCA), and Machine Learning and Data Science
certificates from alx_africa.

---

## Featured project

### [Concrete Compressive Strength Prediction](https://github.com/mayosry-png/concrete-strength-prediction)

Concrete only proves its strength at 28 days, long after it is in the formwork. This project
estimates 28-day strength from the mix design, so a quality-control engineer can rank
candidate mixes before casting and flag a batch whose measured result sits far from what
that mix should have delivered.

- Real laboratory data: the UCI Concrete Compressive Strength dataset (Yeh), 1005 records
  across 428 distinct mix designs.
- Validated on **unseen mix designs**, not on random rows: **RMSE 5.43 MPa, R² 0.908**
  (average strength in the data is 35.3 MPa).
- Six models compared, from a mean baseline to gradient boosting, with model selection
  inside `GroupKFold` cross-validation so the test set never picked the winner.
- The honest part is the validation: the same model scores 4.30 MPa on a naive random split
  and 5.43 MPa on new mixes. That gap is the leak, and the README reports both numbers
  side by side.

`Python` · `scikit-learn` · `pandas` · `Jupyter` · `pytest`

More projects on construction data are in the works.

---

## How I work

- **Validation that survives contact with reality.** Grouped splits, no leakage, and the
  optimistic number reported next to the honest one.
- **Numbers you can trace.** Every figure in a README comes from a script in the repo and a
  file in `reports/`.
- **Process first.** A model is only useful if it answers a question someone on site is
  already asking, and if the uncertainty is stated plainly enough to act on.

## Toolbox

Python · pandas · NumPy · scikit-learn · matplotlib · Jupyter · Git · pytest

Quality systems: ISO 9001, ISO 14001, ISO 45001, FSSC 22000, ISO 37000 · Lean Six Sigma
(DMAIC, SPC, MSA) · process architecture (SIPOC, RACI, TOGAF)

## Get in touch

Email: [ma.yosry@gmail.com](mailto:ma.yosry@gmail.com)
