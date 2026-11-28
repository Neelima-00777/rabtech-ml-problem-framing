# Responsible Data Card — Customer Churn Training Dataset

**Project:** RabTech Academy AI & ML Internship — ML Problem Framing & Responsible Data Card  
**Dataset file:** `customer-churn-training.csv`  
**Version:** Initial draft based on the supplied file  
**Status:** Educational review only; not approved for real customer decisions

## 1. Dataset summary

| Item | Observed value |
|---|---|
| Rows | 12 |
| Columns | 7 |
| Target | `churned` |
| Target encoding | 0 = not churned; 1 = churned (as represented in the file) |
| Class counts | 7 not churned; 5 churned |
| Missing cells | 0 |
| Duplicate customer IDs | 0 |

The dataset is very small. These counts describe only the supplied sample and must not be interpreted as the churn rate of a real customer population.

## 2. Fields

| Field | Apparent meaning | Proposed role / notes |
|---|---|---|
| `customer_id` | Customer identifier | Identifier only; exclude from model features |
| `tenure_months` | Customer tenure in months | Candidate feature; timing must be verified |
| `support_tickets` | Number of support tickets | Candidate feature; aggregation window must be verified |
| `monthly_spend_inr` | Monthly spend in INR | Candidate feature; measurement period must be verified |
| `last_login_days` | Days since last login | Candidate feature; snapshot date must be verified |
| `plan_type` | Basic, Standard, or Pro | Candidate categorical feature; unusually strong association with label in this sample requires investigation |
| `churned` | Binary churn outcome | Target label; never use as an input feature |

## 3. Provenance and collection

- **Source provided to reviewer:** RabTech Academy task download link and the CSV uploaded for this assignment.
- **Original data-generating organization/source:** Not stated in the file.
- **Collection method and date:** Not stated.
- **Sampling method and representativeness:** Not stated.
- **Labeling method and label date:** Not stated.
- **Required action:** Obtain these details from the data owner before any use beyond this educational exercise.

Do not claim the records are real, synthetic, anonymized, or representative unless the data owner confirms this.

## 4. Consent, lawful basis, and permitted use

The CSV does not include consent records, privacy notices, lawful-basis information, retention terms, or permitted-use documentation. These cannot be inferred from the data.

**Required before operational use:** Confirm authorization and purpose compatibility, notice/consent or other applicable lawful basis, access restrictions, retention/deletion rules, and whether the data may be used for model development.

## 5. Sensitive attributes and privacy

No explicit sensitive attribute is apparent from the seven column names. However, the absence of an obvious sensitive column does not prove that the data is non-sensitive or that re-identification is impossible. `customer_id` is a direct identifier-like field and should be removed from model inputs and protected in storage/access.

**Required action:** Ask the data owner whether identifiers are pseudonymous, whether linkage to other data is possible, and whether additional sensitive attributes exist in source systems.

## 6. Data quality and missingness

- Missing values: none observed in the supplied 12 rows.
- Data types: four numeric feature columns, one categorical feature, one identifier, and one binary target.
- Range and semantic checks still required against business definitions (for example, whether negative values are possible and how `last_login_days` is calculated).
- No duplicate `customer_id` values were observed in this file.

A zero-missingness result in this small file does not guarantee future production data will be complete.

## 7. Leakage and validity risks

- The target is `churned`; it must not appear among model input features.
- `customer_id` should be excluded because it is an identifier, not a meaningful customer behavior signal.
- Confirm that tenure, support tickets, spend, and last-login values are calculated strictly as of the prediction timestamp.
- The CSV has no timestamp, label horizon, or feature-window definitions. It is therefore not possible to verify temporal leakage from the file alone.
- In this sample, all five Basic-plan records are labeled churned, while all seven Standard/Pro records are labeled not churned. This perfect separation is suspicious in a 12-row sample. It may reflect how the sample was constructed, a rule used to generate labels, or another artifact. Investigate with the data owner and validate on independent data before using `plan_type`.

## 8. Intended use and prohibited use

**Intended for this assignment:** learning dataset inspection, problem framing, responsible data documentation, and a simple non-ML baseline demonstration.

**Not approved for:** production churn prediction, automated customer contact, pricing/discount decisions, denial of service, eligibility decisions, or claims about real-world model performance.

Any future pilot should use the output only to prioritize human review, after data authorization, validation, and governance approval.

## 9. Limitations

- Only 12 records are supplied.
- The data source, collection method, time period, and representativeness are unknown.
- Churn definition and prediction horizon are not documented.
- Consent/lawful basis and retention details are not included.
- Feature timestamps and aggregation windows are unknown.
- Performance estimates from this sample would be highly uncertain and unsuitable for deployment.

## 10. Responsible-use controls

1. **Abstention:** Do not act on records with missing/invalid inputs, unsupported values, or low model confidence.
2. **Human review:** A trained, authorized person reviews every proposed retention action.
3. **Monitoring:** Track data quality, drift, precision, recall, calibration, subgroup outcomes where lawful and appropriate, complaints, and business impact.
4. **Rollback:** Disable model-assisted prioritization and return to the manual process if leakage, serious data-quality issues, performance deterioration, or harmful disparities are detected.
5. **Security:** Restrict access, protect identifiers, and follow approved retention/deletion procedures.

## 11. Open questions for the data owner

- What is the formal definition of churn and the label look-ahead period?
- What is the snapshot date and intended action window?
- Where did the data originate, how was it sampled, and how were labels assigned?
- Are all features available before the prediction point?
- What authorization, privacy notice/consent or other lawful basis, retention, and access controls apply?
- Does `plan_type` determine or directly influence the label-generation process?
- What are the business costs of false positives and false negatives?

---
**Prepared as:** Initial responsible data-card draft from the supplied CSV. Unknown facts are explicitly marked as unknown rather than assumed.
