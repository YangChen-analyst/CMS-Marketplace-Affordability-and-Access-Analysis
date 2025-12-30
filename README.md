# ACA Marketplace Affordability & Access (PY2026)

Analysis of affordability and access in the ACA Marketplace using CMS Exchange Public Use Files (PUFs).

**Stack:** Python (pandas), Tableau  
**Data:** CMS Exchange PUFs, Plan Year 2026  
**Scope:** Federally-Facilitated Exchange (FFE) states only

---

## Objective

- Measure **affordability** using lowest-cost individual premiums
- Measure **access** using insurer participation
- Use appropriate geographic levels based on ACA rules

---

## Data Sources

CMS Exchange Public Use Files (PY2026):

- **Rate PUF** – Individual premiums by age, rating area
- **Plan Attributes PUF** – Plan metadata and market coverage
- **Service Area PUF** – Issuer coverage by county

---

## Methodology

### Data Preparation
- Filtered to **Individual market** plans
- Standardized premiums to **27-year-old, non-smoker**
- Excluded dental-only plans
- Joined PUFs using CMS identifiers (`PlanId`, `IssuerId`)

### Affordability (Rating Area Level)
- Minimum premium
- Average premium
- Plan count
- Issuer count

> Premiums are evaluated at the **rating area** level, consistent with ACA pricing regulation.

### Access (County Level)
- Issuer count per county
- Plan count per county
- Normalized access score

> Access is evaluated at the **county** level using service area coverage.

---

## Outputs

- `premium_kpi_rating_area_PY2026.csv`  
  Rating-area level affordability metrics

- `marketplace_affordability_access_PY2026.csv`  
  County-level access metrics

---

## Tableau Dashboard

Includes:
- Lowest-cost premium by rating area (state-filtered)
- Premium distribution within states
- Insurer participation by county
- Counties with lowest access scores

---

## Notes

- Exchange PUFs cover **FFE-participating states only**
- Results do not represent State-Based Exchanges (e.g., CA, NY)

---

## Repo Structure

```text
data_raw/          # CMS PUF files
data_processed/    # Cleaned datasets final CSV
notebooks/         # Data prep and analysis
tableau/           # Tableau workbook / screenshots
