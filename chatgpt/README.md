# Diabetes study

Place the original workbook in the data folder next to this notebook folder. Install the packages in requirements.txt in your Python environment and run this command from the folder that contains the notebook.

```sh
long_opt=$(printf '\055\055')
jupyter nbconvert "${long_opt}to" notebook "${long_opt}execute" "${long_opt}inplace" "${long_opt}ExecutePreprocessor.kernel_name=python3" diabetes_study.ipynb
```

The notebook reports F1 and precision first. Look in charts for the figures and open results_summary.json for the scores and model settings.
