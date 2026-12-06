# Reproducing Garg's Principle Research Results

## Overview

This guide supports independent examination of the published Garg's Principle scenarios through ASYSIA Research.

The objective is to help researchers inspect the publicly available inputs, reproduce documented calculations, compare results, and report any discrepancies.

Independent validation is welcome, including findings that disagree with published results.

## 1. Public Research Resources

- Research simulator: https://garg.asysiallc.com/
- Reproduction guide: https://garg.asysiallc.com/reproduction.html
- Research collaboration: https://garg.asysiallc.com/collaborate.html

Publicly available datasets:

- Scenario inputs: https://garg.asysiallc.com/resources/scenario-inputs.csv
- Validation results: https://garg.asysiallc.com/resources/validation.csv
- Scenario definitions: https://garg.asysiallc.com/resources/scenarios.json
- Citation information: https://garg.asysiallc.com/resources/citation.bib

These materials provide a starting point for research reproduction. They do not constitute a complete public release of the private research engine.

## 2. Reproduction Procedure

### Step 1: Select a scenario

Open the ASYSIA simulator and choose one of the six published scenarios.

Record the scenario identifier and input assumptions.

### Step 2: Review the input dataset

Download the scenario input CSV and examine the relevant records.

Review the accompanying reproduction guide for assumptions, calculation conventions, and timing definitions.

### Step 3: Reproduce the analysis

Using the documented inputs and methodology, independently implement or calculate the scenario results.

Document:

- Demand and replenishment assumptions
- Inventory calculation conventions
- Forecast and planning horizon assumptions
- Safety stock assumptions
- Treatment of receipt timing
- Any assumptions not explicitly documented

Do not assume undocumented implementation details.

### Step 4: Compare results

Use the published validation CSV and simulator outputs as reference material.

Compare relevant inventory values, safety stock calculations, and weekly results.

Report differences even when they appear small.

### Step 5: Document discrepancies

For each discrepancy, identify:

- Scenario and relevant period
- Expected or published value
- Independently reproduced value
- Difference between the two values
- Possible explanation
- Supporting calculations or evidence

## 3. Known Limitations

ASYSIA's internal research replay covers six published scenarios.

Four traditional benchmark scenarios have documented receipt-timing differences.

These differences should not be silently normalized or treated as independently resolved.

The publicly available simulator uses published scenario fixtures and is not equivalent to releasing the complete private research engine.

Independent validation remains open.

## 4. Report Your Findings

Use the Independent Validation category in GitHub Discussions:

https://github.com/dineshgarg123/garg-principle/discussions

You can also download the feedback template:

https://garg.asysiallc.com/resources/feedback-template.txt

Suggested discussion title:

Independent Validation — Scenario [ID] — [Brief Finding]

Include your methodology, assumptions, comparison results, limitations, and reproducible evidence.

Use GitHub Issues for a specific documentation defect, broken resource, or reproducible software problem.

## 5. Research Integrity

Both confirming and contradictory findings are welcome.

Please distinguish independently reproduced results from ASYSIA's published reference outputs.

Do not share confidential data, proprietary code, unpublished invention details, personal information, or credentials.

External findings require review before being described as independently validated.

## 6. Attribution

When using published materials, cite the original research appropriately.

Refer to the published paper and accompanying citation resources for bibliographic information.

---

ASYSIA Research — Adaptive Supply Chain Intelligence
