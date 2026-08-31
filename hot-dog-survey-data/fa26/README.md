## Provenance

This data was collected via a survey distributed by our Data Science Projects class to a self-selected pool of respondents. The goal was to determine whether more than 50% of undergraduate students at UVA believe a hot dog is a sandwich.

## Data Dictionary

| Column | Description | Type |
|---|---|---|
| `Timestamp` | Date and time the response was submitted | Datetime |
| `Name` | Name of the respondent | String |
| `Are you an undergraduate student at UVA?` | Whether the respondent is an undergraduate at UVA (`Yes`/`No`) | Boolean |
| `Major` | Respondent's reported major | String |
| `IS A HOT DOG A SANDWICH?` | Respondent's answer to whether a hot dog is a sandwich (`Yes`/`No`) | Boolean |

## Quantification of Uncertainty

- Respondent identities are unverified — some may not actually be UVA students despite claiming to be.
- Some responses may be inaccurate due to misreading the question or providing untruthful answers.
- The sample was not randomly selected, so it may not be representative of the broader UVA undergraduate population.

## Data Cleaning

The raw responses were filtered down to only respondents who indicated they are UVA undergraduates, since that population is the focus of this analysis. The `IS A HOT DOG A SANDWICH?` column was converted from `Yes`/`No` strings to a boolean (`is_hotdog_a_sandwich`) to make it easier to analyze and aggregate. The `Major` field was also stripped of extra whitespace. The `Are you an undergraduate student at UVA?` column was dropped after filtering, since every remaining row is `Yes` and the column no longer carries information.

This left **178** of the original 189 responses. The cleaned dataset is available in [`uva_hotdog_survey_cleaned.csv`](uva_hotdog_survey_cleaned.csv).

## Results

![Bar chart showing 59 (33.1%) of UVA undergraduates answered Yes and 119 (66.9%) answered No to whether a hot dog is a sandwich](hotdog_sandwich_results.png)

## Conclusion

Among the 178 UVA undergraduates who responded, only **33.1% (59)** said a hot dog is a sandwich, while **66.9% (119)** said it is not. This does not support the original hypothesis that more than 50% of UVA undergraduates believe a hot dog is a sandwich — in fact, a clear majority disagree. As noted above, this conclusion is limited by the non-random, self-selected nature of the sample.
