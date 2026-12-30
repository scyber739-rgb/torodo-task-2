# Task 3: Threat Hunt in DNS Logs

This folder contains the work and evidence for the basic Task 3 DNS threat-hunting submission.

## Scope

The review follows the six required task steps:

1. Read the DNS background in `HUNT-BRIEF.md`.
2. Run `starter/first_look.py` against the two packed DNS log files.
3. Calculate the 20 most-queried domains and 10 most-active devices.
4. Exclude services listed in `network/known_services.csv`.
5. Review remaining activity for repeated, regularly spaced queries and unusually long or random-looking names.
6. Map the selected activity to a device using `network/assets.csv` and `network/dhcp_leases.csv`, then document one evidence-backed finding.

## Required source files

- `HUNT-BRIEF.md`
- Both packed files from `logs/`
- `network/known_services.csv`
- `network/assets.csv`
- `network/dhcp_leases.csv`
- `starter/first_look.py`

The source files will be added before analysis. No domain or IP address from the logs will be opened, scanned, or searched externally.

## Submission outputs

Analysis results, supporting evidence, and the 6–8 sentence finding will be added after the source data has been reviewed. No findings or counts are pre-filled.

## Reproducibility

All reported counts and conclusions must be traceable to the supplied files and reproducible from the analysis steps.