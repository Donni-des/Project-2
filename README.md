# Does DDB2 expression respond to p53 loss?

## Research question

Does DDB2 expression vary between TP53 wild-type and TP53-mutant prostate tumours, and what direction if so?

## Assigned gene and cancer type

- **Gene:** DDB2 (damage-specific DNA binding protein 2)
- **Cancer type:** Prostate adenocarcinoma (PRAD)

## How to run the notebooks

1. Open the notebooks in Google Colab from this GitHub repository
2. Save a copy of each notebook into Google Drive
3. Enter assigned Sussex username in the 'Student_ID' variable in the setup cell with the required datasets being downloaded if needed
4. Select the **Run all** to run cells in order

- 1st cohort table cleans the clinical phenotype data and makes a cohort summary
- 2nd p53 analysis examines gene expression on cancer types with a two-sided Mann-Whitney U test, makes a figure and finds whether expression is correlated with TP53 mutation status.
- Extension (option A) investigates if TP53 copy-number loss is correlated with DDB2 expression in wild-type prostate tumours. a threshold of -0.3 on the log2 copy-number ratio scale used to classify deletion

All three notebooks use separate datasets and can run independently 

## Conclusion

DDB2 expression is significantly higher in TP53 wild-type prostate adenocarcinoma (PRAD) compared to TP53-mutant tumours (median difference = -0.48 log2 units, p = 2.75 x 10-7), consistent with p53's positive regulation of DDB2.
