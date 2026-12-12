# Cybersecurity Risk Disclosure Around the SEC’s 2023 Rule

**COMPSS 211A Final Project — Team 9**

**Team members:** Lillian He, Tianqing Xu, Juan Yang, and George Yu.

This project examines how cybersecurity-related language in the Item 1A Risk Factors sections of Adobe, Microsoft, and Oracle annual 10-K filings changed from 2021 to 2025 around the SEC’s 2023 cybersecurity disclosure rule. We ask whether firms facing the same regulatory change adjusted their disclosure language in similar ways. Corporate risk disclosures are a form of organizational communication shaped by regulatory expectations and firm-specific choices.

- [Final project website (GitHub Pages)](https://lillianhe629.github.io/team-9-project/)
- [Website source (HTML)](docs/index.html)
- [Final analysis notebook](sec_edgar_student_starter/SEC_Item1A_Final_Analysis.ipynb)
- [SEC rule compliance guide](https://www.sec.gov/resources-small-businesses/small-business-compliance-guides/cybersecurity-risk-management-strategy-governance-incident-disclosure)

## Data and ethics

The course-provided dataset contains 15 Item 1A sections from public SEC EDGAR annual 10-K filings: five each for Adobe (ADBE), Microsoft (MSFT), and Oracle (ORCL), filing years 2021–2025. Each row represents one company's Item 1A in one filing year. We use Item 1A because it is available before and after the rule. Filing year is distinct from fiscal period end date.

All 15 expected company-year observations are present; the extracted sections contain 9,722–11,957 words. Automated extraction can retain page numbers, navigation text, or headings. For reproducibility the final notebook uses the supplied `sec_risk_factors.csv` and its word counts. The filings are public corporate documents. Source URLs are retained, and readers can reconstruct the dataset from [SEC EDGAR](https://www.sec.gov/edgar) or use the course starter notebook. Share only permitted data and derived results; keep credentials and restricted material outside the repository.

## Methods

1. **Keyword density:** Count five groups of cybersecurity expressions (cybersecurity, cyberattack/cyber-attack, cyber threat, ransomware, and data breach), ignoring capitalization. Divide the count by the Item 1A word count and multiply by 10,000.
2. **Pre/post comparison:** Classify filings by fiscal period end date using December 15, 2023 as the annual disclosure compliance threshold. Repeat using July 26, 2023, the rule adoption date, as a sensitivity check.
3. **SEC-reference split:** Flag keyword matches within 250 characters on either side of SEC-related expressions (SEC, Securities and Exchange Commission, Form 8-K, or Item 1C). Calculate separate rates for flagged and remaining matches.
4. **Manual validation:** Randomly sample five matches per firm (seed 42), read their context, and classify them as Risk-related, Compliance-related, Heading only, or Unclear. Two team members reviewed the excerpts and resolved disagreements through discussion.

Semantic embeddings were explored during development. The final analysis uses the keyword approach because embedding long documents introduces truncation and mixes cybersecurity language with unrelated topics.

## Findings

**Figure 1.** Cybersecurity keyword mentions per 10,000 Item 1A words, by filing year.

![Keyword density trend across the three firms, 2021–2025](docs/cyber_keyword_trend.png)

Adobe rose sharply from 6.39 in 2023 to 16.46 in 2024 and 17.35 in 2025. Microsoft was already rising before the rule, and Oracle remained comparatively stable.

| Firm | Compliance threshold pre → post | Adoption date pre → post |
| --- | --- | --- |
| Adobe | 7.61 → 17.35 (+127.96%) | 4.66 → 16.90 (+262.76%) |
| Microsoft | 14.04 → 16.25 (+15.75%) | Unchanged |
| Oracle | 6.97 → 7.75 (+11.21%) | Unchanged |

Adobe's 2024 filing covers a fiscal period ending December 1, 2023. Its classification changes under the two cutoffs, leaving one or two post-rule observations. The direction of change is consistent, while the percentage is sensitive to the cutoff.

**Figure 2.** Keyword mentions near SEC references and other keyword mentions.

![Keyword rates split by proximity to SEC references](docs/cyber_keyword_sec_split.png)

Adobe had four of sixteen matches near SEC references in its 2024 filing and three of seventeen in 2025. Its remaining keyword rate still grew from 6.39 in 2023 to 12.34 in 2024. Microsoft and Oracle had no flagged matches under this proximity rule. The flagged matches account for part of Adobe's measured increase.

Manual review of 15 sampled matches found six risk-related, seven compliance-related, two heading-only, and zero unclear matches. A keyword rate therefore captures multiple kinds of language. The reviewed examples are available in the [validation CSV](sec_edgar_student_starter/keyword_validation_reviewed.csv).

## Interpretation and limitations

The companies exhibit different disclosure trajectories around the same regulatory change. Adobe's increase is particularly pronounced, and some of its matches appear near SEC-related wording. The results are descriptive: the design has no comparison group and cannot identify the causal effect of the rule or changes in actual cybersecurity risk.

- The sample covers only three selected firms and 15 filings.
- Item 1A provides an indirect signal because the rule's new annual cybersecurity disclosures are mainly in Item 1C.
- Keyword matches can include headings, compliance references, and repeated words in the same sentence. The dictionary can also miss relevant language.
- Fiscal year-end dates and the two cutoffs affect pre/post sample sizes and estimates.
- The manual review covers only 15 matches. Proximity to SEC terms is an approximate indicator of regulatory language.
- Automated text extraction may retain boundary artifacts.

## Reproduce the analysis

1. Clone this repository and open its root directory in VS Code.
2. From the repository root, run `uv sync --frozen` and select the project `.venv` as the notebook kernel.
3. Open [SEC_Item1A_Final_Analysis.ipynb](sec_edgar_student_starter/SEC_Item1A_Final_Analysis.ipynb). The working directory should be `sec_edgar_student_starter/`, alongside `sec_risk_factors.csv`.
4. Restart the kernel and run the notebook from top to bottom. Keep `keyword_validation_reviewed.csv` in the same directory so the reviewed labels can be read.
5. Compare the generated tables and figures with the corresponding website findings. The notebook generates the analysis files below; copies of the final figures are in `docs/` for the website.

| File | Purpose |
| --- | --- |
| [sec_risk_factors.csv](sec_edgar_student_starter/sec_risk_factors.csv) | Course-provided Item 1A data |
| [cybersecurity_analysis_results.csv](sec_edgar_student_starter/cybersecurity_analysis_results.csv) | Filing-level keyword results |
| [pre_post_comparison.csv](sec_edgar_student_starter/pre_post_comparison.csv) | Before/after summary |
| [sec_rule_split.csv](sec_edgar_student_starter/sec_rule_split.csv) | SEC-reference proximity results |
| [keyword_validation_reviewed.csv](sec_edgar_student_starter/keyword_validation_reviewed.csv) | Reviewed keyword contexts and labels |
| [`docs/index.html`](docs/index.html) | Final website report |

Earlier exploratory files, including `eda_analysis.ipynb` and semantic-distance outputs, remain in `sec_edgar_student_starter/` for development history. Dependencies and exact versions are recorded in `pyproject.toml` and `uv.lock`.

## References

- U.S. Securities and Exchange Commission. [EDGAR](https://www.sec.gov/edgar), annual 10-K filings of Adobe, Microsoft, and Oracle (Item 1A).
- U.S. Securities and Exchange Commission. [Cybersecurity Risk Management, Strategy, Governance, and Incident Disclosure](https://www.sec.gov/resources-small-businesses/small-business-compliance-guides/cybersecurity-risk-management-strategy-governance-incident-disclosure).
- DiMaggio, P. J., & Powell, W. W. (1983). The iron cage revisited: Institutional isomorphism and collective rationality in organizational fields. *American Sociological Review, 48*(2), 147–160.
- Software: Python, pandas, matplotlib, and Python's `re` module.
