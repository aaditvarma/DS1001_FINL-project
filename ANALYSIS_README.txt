DS1001 Final Project - completed analysis

Repository: https://github.com/aaditvarma/DS1001_FINL-project
Google Doc: https://docs.google.com/document/d/1h4iktcIHKx90w4WcwNjYi32u5vRB4GAE3aObbtiOlPY

Open Final_Project_Notebook.ipynb from the project root. Place the course dataset at data/raw/bank_final.csv. The raw CSV is omitted
from the public repository and public archive; it remains in the local download. All 23 code cells executed without errors in the Codespace.
The eight recommended extensions were installed; see extensions-installed.txt.
Create .venv, install requirements.txt, and select its Python kernel to rerun.
Python and package versions plus dataset SHA256 are in codespace-verification.json.

k=9: accuracy 0.8827641531; matrix [[7619,73],[950,84]].
All 10 k values (3-12), 28 features, group metrics, and figures were checked.
Copilot transcripts and actual setup/notebook screenshots are included.

Limitations: The course notebook scales before splitting and selects k using
test comparisons. Results are exploratory; stronger validation should fit
preprocessing on training data and reserve a fresh untouched test set.
Duration is unavailable before a call ends. Fairness ratios do not prove fairness.
The reflection uses only this analysis; review it for personal fit.
Nothing was submitted.
