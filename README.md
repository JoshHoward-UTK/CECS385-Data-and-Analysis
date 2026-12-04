# CECS 385 Data and Analysis Materials

Josh Howard | In-Person Purchase Amounts by Payment Method

This archive contains the public-use data, survey documentation, and code for comparing in-person purchase amounts by payment method in October 2024. The data and survey instruments come from the Federal Reserve Bank of Atlanta’s 2024 Diary of Consumer Payment Choice.

## Files in this archive

| File | Contents |
| --- | --- |
| `data/dcpc_2024_tranlevel_public.csv` | Transaction records with purchase amounts, payment instruments, devices, and merchant categories. |
| `data/dcpc_2024_indlevel_public.csv` | Respondent records with age and household income used in the pooled model. |
| `data/dcpc_2024_daylevel_public.csv` | Diary-day records with the survey weights used for the weighted comparison. |
| `documentation/dcpc2024_codebook.pdf` | Official definitions and coding for the public-use data. |
| `documentation/data_dictionary.csv` | Names, types, definitions, units, and sources for the fields in the cleaned analysis data. |
| `documentation/2024_DCPC_consent_survey-diary_recruitment_survey.pdf` | Consent and recruitment survey. |
| `documentation/2024_DCPC_Day_0_questionnaire.pdf` | Questionnaire for diary Day 0. |
| `documentation/2024_DCPC_Days_1-3_questionnaire.pdf` | Questionnaire used for diary Days 1 through 3. |
| `Analysis/Final_Project_Analysis.ipynb` | Google Colab notebook with the cleaning steps, joins, summary tables, regressions, survey-weight comparison, and Tableau exports. |
| `Analysis/analysis.py` | Functions used by the notebook and a standalone script that reproduces the final analysis from the source data. |

## How to reproduce the analysis

**In Google Colab.** Unzip the archive, then open `Analysis/Final_Project_Analysis.ipynb` in Colab. Upload the three CSVs from `data/` and `Analysis/analysis.py` directly to `/content` using the Files panel. Keep the script named `analysis.py` and run all cells from top to bottom. The last cell writes the report tables and Tableau data.

**In local Python.** Open a terminal in the extracted `Data and Analysis Material` folder. The analysis was verified with Python 3.12.16 and the package versions below.

```sh
python -m pip install pandas==2.2.3 numpy==2.3.5 scipy==1.17.0 matplotlib==3.10.8
python Analysis/analysis.py --data data
```

The script writes the cleaned data and statistical outputs to a new `outputs/` folder. The final analysis should contain 11,548 purchases from 3,738 respondents. The main regression uses 2,066 purchases from 648 respondents.
