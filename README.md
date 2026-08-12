# AI-assisted proprietary indicator to SDMx worked example

This package demonstrates the modernisation of a fictional proprietary statistical production process for a healthcare indicator.

## Indicator

Synthetic 30-day unplanned readmission rate after acute inpatient discharge. Denominator: eligible discharges excluding deaths and acute transfers. Numerator: eligible discharges followed by an emergency readmission within 1-30 days. This is an illustrative definition and is NOT an official NHS indicator.

The example is deliberately synthetic. It is not an official NHS indicator and should not be used for operational reporting.

## Legacy process

The starting point is intentionally conventional:

PAS CSV extract → Excel provider lookup → SQL/Excel derivations → eligibility filter → 30-day readmission flag → GROUP BY → numerator/denominator → rounded percentage → wide CSV/dashboard feed.

The legacy publication exposes 12 provider-quarter rows.

## SDMx realisation

The equivalent statistical product uses:

- Concept Scheme: `AHI:CS_READM30(1.0)`
- Data Structure Definition: `AHI:DSD_READM30(1.0)`
- Dataflow: `AHI:DF_READM30(1.0)`
- Dimensions: `FREQ`, `REF_AREA`, `SEX`, `AGE`, `INDICATOR`, `STATISTIC`, `TIME_PERIOD`
- Measure: `OBS_VALUE`
- Attributes: `UNIT_MEASURE`, `DECIMALS`, `OBS_STATUS`

Numerator, denominator and rate are observations in the same cube, distinguished by `STATISTIC`.

## Files

- `AI_SDMx_Indicator_Modernisation_Worked_Example.xlsx` - full worked analysis, mappings, DSD design and reconciliation.
- `legacy_indicator_output.csv` - the proprietary wide publication.
- `sdmx_readmission_data.csv` - SDMX-CSV 3.x-style data message using `STRUCTURE`, `STRUCTURE_ID` and `ACTION` plus DSD components.
- `sdmx_readmission_data.json` - SDMX-JSON 2.1.0 data-message representation aligned with the SDMX 3.1 field guide.
- `sdmx_structure_manifest.json` - explanatory, non-normative structural manifest for the Concept Scheme, codelists, DSD and Dataflow.
- `readmission_transform.vtl` - illustrative VTL 2.1-style transformation logic. It has not been executed against a particular VTL engine.
- `reconciliation.csv` - proves that the 12 legacy headline cells match the equivalent SDMx observations.
- `SDMx_Indicator_Explorer.html` - self-contained interactive demonstration of the value of the SDMx model.

## Why the explorer is useful

The explorer is the alternative to ReSpec for this use case. Instead of documenting the transformation as a specification, it demonstrates the operational consequence of SDMx:

- build a stable series key from dimensions;
- select any provider or aggregate;
- select sex and age breakdowns without redesigning a workbook;
- switch between RATE, NUM and DEN using one structure;
- display the unit and precision as metadata;
- show the same observations as data, metadata or machine-oriented JSON.

The point is that the output becomes a reusable statistical product rather than another bespoke report layout.
