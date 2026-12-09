# TCGA-p53-Capstone-Project
## Project question: 
In liver hepatocellular carcinoma (LIHC), does PLK1 expression respond to a loss of p53 function? This project utilises data from The Cancer Genome Atlas (TCGA) to examine the relationship between PLK1 expression and TP53 status by systematically comparing tumour samples with normal tissue, as well as analysing  differences between TP53-mutant and TP53-wild-type tumours.

## Gene and cancer type:
- **Gene:** PLK1 (Polo-Like Kinase 1)

- **Cancer type:** LIHC (Liver Hepatocellular Carcinoma)

## Repository contents
- `FINAL_01_cohort_table.ipynb` - The patient cohort is cleaned and summarised, producing statistics.
- `FINAL_02_p53_analysis.ipynb` - PLK1 expression is examined across cancer types; LIHC normal and tumour samples are compared; an analysis of differences between TP53-mutant and wild-type tumours is carried out, and the expression differences are visualised using box plots.
- `Copy_of_03_extension.ipynb` - Option A. An investigation into TP53 copy-number loss in LIHC TP53 wild-type tumours.

## How to run the project
All notebooks can be opened directly in Google Colab by pressing the 'Open in Colab' button at the top left of each notebook, or in Visual Studio Code, the repository can be cloned by opening the command palette (Ctrl + Shift + P), selecting 'Git: Clone', and pasting this repository's URL. Once the repository has been cloned, the project folder can be opened, and notebooks can run using Python and Jupyter extensions.
A Sussex username is required in the STUDENT_ID variable in the setup cell. After this is added, the cells can then be run in order.

Notebook 01 is independent. Notebook 02 automatically downloads its required expression data from the first cell and does not depend on notebook 01. In notebook 03, the setup cells should run first, and then all cells in option A only. Run all or Restart and run all are not appropriate for this notebook as the untouched options contain `NotImplementedError`.

## One-sentence answer
Expression of PLK1 was significantly higher in LIHC tumours with a TP53 mutation and in TP53 wild-type tumours with TP53 copy-number loss, suggesting an association between reduced p53 function and increased PLK1 expression, which potentially reflects greater proliferative activity.
