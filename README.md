# Cybersecurity Risk Disclosure Around the SEC’s 2023 Rule

This project examines how cybersecurity-related language in the Item 1A Risk Factors sections of three software companies’ annual 10-K filings changed around the SEC’s 2023 cybersecurity disclosure rule. We compare filings from Adobe, Microsoft, and Oracle between 2021 and 2025.

Our analysis combines quantitative text measures with manual validation. We first inspect the extracted Item 1A texts and document remaining boundary artifacts, then identify a narrow set of cybersecurity terms and calculate standardized frequencies per 10,000 words. We compare patterns across companies and between the pre-rule and post-rule periods. SEC and Federal Register records will provide the regulatory timeline for the final report.

The analysis is descriptive. It identifies changes that occurred around the regulatory development but does not establish that the SEC rule caused those changes.



## Project overview

- **Research question:** How did cybersecurity-related language in Item 1A Risk Factors change among Adobe, Microsoft, and Oracle around the SEC’s 2023 cybersecurity disclosure rule?
- **Team members:** Lillian He, Tianqing Xu, Juan Yang, and George Yu.
- **Unit of analysis:** One company-year Item 1A Risk Factors section from an annual 10-K filing.
- **Data source:** SEC EDGAR annual 10-K filings. SEC and Federal Register records will be added for the policy timeline.
- **Coverage:** Adobe, Microsoft, and Oracle, filing years 2021–2025, for a total of 15 filings.
- **Method:** Extraction-quality checks, a narrow non-overlapping cybersecurity keyword dictionary, standardized frequencies per 10,000 words, descriptive pre/post comparisons, and manual review of selected keyword contexts. A cleaned-text version will be used for the final estimates after boundary review is complete.
- **Preliminary result:** The narrow-dictionary measure increases in the post-rule period for all three firms, but the magnitude differs substantially: Adobe shows the largest increase, Microsoft a more moderate increase, and Oracle a comparatively small change.
- **Important limitation:** The project analyzes Item 1A rather than companies’ complete cybersecurity disclosures. The 2023 rule created a separate Item 1C for cybersecurity reporting, so relevant language may move outside Item 1A. The small descriptive sample does not support causal or sector-wide conclusions.

## Start here

One teammate creates the repository from this template with **Use this
template** on
[macss-berkeley/compss-211a-project-template](https://github.com/macss-berkeley/compss-211a-project-template),
then invites the other teammates as collaborators. The team should have only
one shared project repository.

Every teammate then:

1. accepts the GitHub invitation;
2. clones the repository with GitHub Desktop;
3. opens the complete repository folder in VS Code;
4. opens a terminal in that folder and runs:

   ```bash
   uv sync --frozen
   ```

5. selects the `.venv` environment as the Python interpreter and notebook
   kernel in VS Code.

Use `uv sync --frozen --all-groups` only if your project needs the larger NLP
packages used in the optional course materials. Ask the instructional team
before adding a package or changing the environment files.

## What goes where?

```text
.
├── README.md        project question, run order, and main findings
├── docs/            final project website published with GitHub Pages
├── notebooks/       exploration, analysis, figures, and explanations
├── scripts/         repeated tasks that should run the same way each time
├── data/            permitted small data files or data-access instructions
├── pyproject.toml   readable Python and package requirements
└── uv.lock          exact versions used by the team
```

### Start in a notebook

For most of this project, a notebook is the right place to work. Use a
notebook when you are:

- exploring unfamiliar data;
- trying a method for the first time;
- inspecting tables, plots, or individual texts;
- combining code, results, and written interpretation;
- preparing an analysis that a reader should follow step by step.

Give notebooks numbered names so their order is visible, for example:

```text
notebooks/01_explore_data.ipynb
notebooks/02_prepare_text.ipynb
notebooks/03_analyze_text.ipynb
notebooks/04_make_figures.ipynb
```

Not every project needs four notebooks. Use only the files that make your work
easier to understand.

### Move a repeated task into a script

A script is an ordinary Python file ending in `.py`. Create one when a step is
settled and you need to run it the same way more than once. Good candidates
include downloading data, cleaning raw files, or producing final tables and
figures.

For example:

```text
scripts/download_data.py
scripts/prepare_data.py
scripts/make_final_figures.py
```

Run a script from the repository folder:

```bash
uv run python scripts/prepare_data.py
```

Do not turn code into a script merely because it looks more professional. A
short, readable notebook is better than a script nobody on the team
understands. When you do create a script, first make the code work in a
notebook, simplify it, and make sure another teammate can explain what it does.

## Suggested project workflow

A simple notebook-first workflow is:

1. explore the data in `notebooks/01_explore_data.ipynb`;
2. document the data source and sharing limits below;
3. test cleaning and analysis steps in small notebook cells;
4. move only stable, repeated tasks into `scripts/`;
5. restart each important notebook and run it from top to bottom;
6. record the final run order in this README;
7. build the web report in `docs/index.md` from results you have verified.

### Current run order

Run the project from the repository root in the following order:

1. Confirm that `sec_edgar_student_starter/sec_risk_factors.csv` is available.
2. Open `sec_edgar_student_starter/eda_analysis.ipynb` and select the project `.venv` kernel.
3. Restart the kernel and run all cells from top to bottom. The notebook checks coverage, applies the narrow keyword dictionary, constructs the pre/post comparison, draws the figures, and creates a manual-validation sample.
4. Review `sec_edgar_student_starter/keyword_validation_sample.csv` and complete the `is_relevant` and `notes` columns before treating the keyword results as final.
5. Verify the generated tables and figures against the notebook outputs, then use the verified results in `docs/index.md`.

The current analysis files remain in `sec_edgar_student_starter/`. Before final submission, stable notebooks, data documentation, and public-safe figures should be moved to the standard `notebooks/`, `data/`, and `docs/assets/` folders, with paths updated accordingly.

## Working together with GitHub

Do not do substantial project work directly on `main`. For each small task:

1. switch to `main` in GitHub Desktop and **Fetch origin**;
2. pull any new commits;
3. create a short branch named for the task, such as `document-data-source` or
   `add-first-figure`;
4. make one focused change;
5. inspect the changed files in GitHub Desktop;
6. commit with a message that describes the result;
7. publish the branch and open a pull request;
8. ask a teammate to review it;
9. merge only after the reviewer understands and approves the change;
10. switch back to `main` and pull the merged commit.

### Notebook rule

Only one person should edit a particular notebook at a time. Before editing:

- tell the team which notebook you are taking;
- pull the latest `main` and create a branch;
- keep the change focused and merge it promptly;
- restart the notebook and run all cells before requesting review;
- tell the team when the notebook is available again.

Notebook files contain code, prose, outputs, and metadata, so simultaneous
edits can produce conflicts that are hard to resolve safely. If a notebook
conflict occurs, work with the other author and rerun the final notebook. Do
not blindly choose “ours” or “theirs.”

## Team agreements

Complete this section during the repository-setup lab.

- **Who may merge pull requests?** [Decision]
- **Who currently owns each notebook?** [Decision]
- **Where will the team record tasks?** [Decision]
- **How will the team review code it did not write?** [Decision]
- **What is the next task, and who owns it?** [Decision]

## Data and privacy

- **Source and access method:** Public SEC EDGAR 10-K filings supplied through the course starter dataset, with a source URL and source hash for each filing. SEC and Federal Register records will be used to document the policy timeline in the final report.
- **Coverage:** Fifteen original annual 10-K filings: Adobe, Microsoft, and Oracle for filing years 2021–2025. The text dataset contains Item 1A Risk Factors only; Item 1C and other filing sections are excluded from the main text measure.
- **Unit of analysis:** One company’s Item 1A section in one filing year.
- **Quality checks:** All 15 expected company-years are present, with no missing risk text, source URL, or word count. Extracted sections range from 9,722 to 11,957 words. Adobe 2022–2024 and Microsoft 2021–2025 contain minor trailing page or navigation artifacts that require cleaning or manual confirmation.
- **Ethics and privacy:** The filings and regulatory records are public corporate documents and contain no private research participants. The principal ethical concern is accurate interpretation rather than personal privacy.
- **What may be committed:** Public source links, course-provided text data when permitted, analysis code, small derived CSV files, validation records, and public-safe figures.
- **What must stay outside GitHub:** Credentials, API tokens, `.env` files, private data, and any material whose license or course terms prohibit redistribution.
- **How to reconstruct the data:** Use the SEC source URLs in `sec_risk_factors.csv`, or rerun the course starter notebook with an SEC-compliant user-agent after confirming the sample and access instructions.

Never commit passwords, API keys, tokens, `.env` files, private data, or files
you do not have permission to share. The template ignores `data/raw/` and
`data/private/`, but a `.gitignore` rule is not a substitute for checking every
commit.

## Results and interpretation

- **Preliminary main finding:** Using a narrow, non-overlapping keyword dictionary, average cybersecurity mentions per 10,000 words are higher in the defined post-rule period for all three firms. The estimated changes are approximately 128% for Adobe, 16% for Microsoft, and 11% for Oracle. Adobe therefore shows the largest measured shift, while Oracle is comparatively stable.
- **Evidence:** `sec_edgar_student_starter/eda_analysis.ipynb`, `cybersecurity_analysis_results.csv`, `pre_post_comparison.csv`, and the keyword-density trend figure.
- **Validation:** The dataset has complete company-year coverage and reproducible word counts. The narrow dictionary avoids the earlier double counting caused by overlapping terms such as `cybersecurity`, `cyber`, and `security`. A stratified sample of keyword contexts is stored in `keyword_validation_sample.csv`; its human-review fields must be completed before the result is described as fully validated.
- **Interpretation:** The timing and magnitude of change differ across firms. This variation is consistent with firms adapting their disclosure language differently, rather than responding in a single uniform way.
- **Limitations:** The sample contains only 15 filings from three firms. Keyword frequency measures prominence, not disclosure quality or actual cyber risk. Filing year and fiscal report year differ, and the pre/post classification depends on the chosen rule-effective date. Item 1C is outside the main dataset. Remaining extraction artifacts and dictionary false positives may affect the estimates.
- **Strongest claim supported:** Cybersecurity-related language in Item 1A changed around the SEC’s 2023 rule, with a much larger measured increase for Adobe than for Microsoft or Oracle under the current dictionary and period definition.
- **Claim not supported:** The analysis cannot establish that the SEC rule caused the changes, that the firms’ actual cybersecurity risk increased, or that the pattern generalizes to the software industry.

## Final project website

The website is your final written product and the surface your team will
present from. You do not need to write a separate report or create a separate
slide deck.

Start with `docs/index.md`. The template asks for:

- the research question and why it matters;
- the data source, unit of analysis, coverage, and ethical considerations;
- methods explained in clear language;
- findings supported by readable figures or tables;
- interpretation, limitations, and claims the evidence does not support;
- reproducibility information and a link to the repository;
- references.

This is a web report, not a web-design assignment. Use the provided Markdown
template and simple theme. You are graded on the quality of the research,
evidence, interpretation, reproducibility, and communication—not on custom
HTML, CSS, or JavaScript.

### Publish with GitHub Pages

1. Edit `docs/index.md` and save public-safe figures in `docs/assets/`.
2. Push the finished work to `main` through the normal branch and pull-request
   workflow.
3. On GitHub, open **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main`, and select the `/docs`
   folder.
5. Open the published URL and check every section, image, and link.

GitHub Pages sites are public. Do not publish restricted data, identifying
information, credentials, or material you do not have permission to share.
If the topic or data cannot be discussed safely on a public page, contact the
instructional team early for a sanitized or offline alternative.

Before presenting, print or export the website to PDF. This is only an
archival copy and offline backup; it is not a separate report.

## Before submitting

- [ ] Every teammate can clone and open the repository.
- [ ] `uv sync --frozen` creates the supported environment.
- [ ] The README gives the actual run order.
- [ ] Important notebooks run from top to bottom in a fresh kernel.
- [ ] Scripts can be run from the repository folder with their documented
      command.
- [ ] The website includes the required research, evidence, interpretation,
      limitation, reproducibility, and reference sections.
- [ ] Figures and reported values match the notebooks and scripts.
- [ ] The GitHub Pages URL works in a signed-out browser.
- [ ] A PDF snapshot of the website is ready as a presentation backup.
- [ ] The data source, exclusions, and sharing limits are documented.
- [ ] No credentials, restricted data, or accidental large files are present.
- [ ] The final contribution of each team member is recorded.
