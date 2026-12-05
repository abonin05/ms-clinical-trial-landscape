# ms-clinical-trial-landscape

A Python notebook that downloads every multiple sclerosis study from the
ClinicalTrials.gov API (3,976 studies) and analyzes trial phases, status,
sponsors, and registration trends over time.

## What it does
1. Pulls all MS studies from the ClinicalTrials.gov API, handling pagination.
2. Cleans the nested JSON into a pandas table and merges sponsor name variants.
3. Charts trial phase and status, top sponsors, and new studies per year.

## Findings
- Phase 2 is the most common trial phase (405 interventional trials).
- Biogen is the top sponsor (178 studies). Roche / Genentech ranks #5 of
  1,194 sponsors with 54 studies.
- New MS studies averaged about 250 per year over the last five full years,
  up from about 202 in the five years before.

## Charts
![Trials by phase and status](1_phase_status.png)
![Top sponsors](2_top_sponsors.png)
![New studies per year](3_trials_by_year.png)

## Tools
Python, pandas, matplotlib, requests, Google Colab

## How to run
Open MS_Clinical_Trial_Landscape_Analysis.ipynb in Google Colab and run all
cells. To explore another disease, change the CONDITION variable in the first
cell.

## Notes
Built in Google Colab with Claude as a coding assistant. Results were checked
against the ClinicalTrials.gov website. Counts reflect registered studies, not
patients or approvals. Registration became mandatory for many trials in
2005 to 2007, so part of the rise over time reflects more trials being
registered, not only more trials being run.
