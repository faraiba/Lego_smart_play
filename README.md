# LEGO SMART Play – Digital Marketing Audit

## Project overview

This repository contains supporting datasets and sentiment analysis outputs for an individual digital marketing course project at Aalborg University. The report critically evaluates LEGO's SMART Play digital marketing strategy during the pre-launch period, **4 January–28 February 2026**.

The audit examines LEGO's digital media mix, social media engagement, influencer marketing, customer journey and marketing effectiveness. The report uses secondary data and applies the 7D, POE, SMMS, 4E, RACE and SOSTAC frameworks. Sentiment analysis is supplementary evidence rather than the primary focus of the audit.

## Repository contents

| File | Description |
| --- | --- |
| `LEGO_comments.xlsx` | Raw social media comment extraction. Contains 2,990 non-empty records before preprocessing, including incomplete and irregularly formatted entries. |
| `LEGO_sentiment_results(1).xlsx` | Intermediate export containing 2,604 comment IDs, post IDs and comment texts. The prediction and metadata columns are empty in this version. |
| `LEGO_validation.xlsx` | Manual sentiment annotation worksheet containing 100 sampled comments. |
| `LEGO_Final_Analysis(1).xlsx` | Consolidated analysis workbook containing 2,604 classified comments, sentiment summaries and final validation metrics. This is the authoritative workbook for the reported results. |

## Analytical workflow

1. Collect publicly accessible comments from selected Facebook, Instagram and TikTok posts using CommentsToSheets.
2. Clean the extracted records, standardise platform labels and associate comments with campaign post IDs.
3. Classify comments as positive, neutral or negative using a pretrained multilingual XLM-RoBERTa sentiment model.
4. Manually label a sample of 100 comments and compare the classifications against the model predictions.
5. Aggregate results at overall, platform and post levels for interpretation alongside the campaign's quantitative performance and qualitative content analysis.

Python, pandas and transformer-based sentiment classification were used in the analysis. The repository provides the Excel datasets and saved outputs; the original processing code and model environment are not included.

## Final analysis workbook

| Worksheet | Purpose |
| --- | --- |
| `Sentiment_Data` | Processed comments, platform and post identifiers, predicted sentiment and model confidence. |
| `Overall_Sentiment` | Sentiment counts and percentages across the complete analysed sample. |
| `Platform_Sentiment` | Sentiment counts by Facebook, Instagram and TikTok. |
| `Post_Sentiment` | Sentiment counts across 22 post IDs. |
| `Model_Validation` | Final manual labels and corresponding predictions for 100 comments. |
| `Validation_Metrics` | Accuracy, macro F1 and Cohen's kappa. |
| `Theme_Analysis` | Placeholder worksheet; no populated thematic analysis is included. |

## Results summary

| Sentiment | Count | Percentage |
| --- | ---: | ---: |
| Positive | 849 | 32.6% |
| Neutral | 1,099 | 42.2% |
| Negative | 656 | 25.2% |
| **Total** | **2,604** | **100.0%** |

The final manual validation produced an accuracy of **61%**, a macro F1 score of **0.604** and Cohen's kappa of **0.418**. Five manual labels in the standalone validation worksheet differ from the final validation worksheet; the reported metrics refer to the latter.

These findings are exploratory. Automated classification errors, a single manual annotator, unequal comment sampling and platform-specific measurement differences limit generalisability. Public engagement and sentiment indicators do not establish conversion, attribution or commercial effectiveness.

## Data sources and ethical considerations

The comments originate from publicly accessible LEGO campaign publications on Facebook, Instagram and TikTok. Public availability does not imply consent to redistribute identifiable personal data. Before making this repository public, remove usernames, profile information, comment identifiers, timestamps and any identifying text or additional export columns; preferably share only aggregate or appropriately de-identified data. Use a private repository if the original comment-level files are required for assessment.

This is an independent academic project and is not affiliated with or endorsed by the LEGO Group. The original comments and platform content remain subject to the rights of their respective owners; no open-data licence is asserted for them.

## Declaration of AI use

Generative AI tools were used to support report structuring, literature identification, coding for data analysis, visualization/ image generation to establish concepts and language refinement. AI-assisted outputs were critically reviewed, and the author takes responsibility for the final analysis, interpretation, recommendations and academic integrity of the report.

