Diabetes study notebook

What this folder holds

  diabetes_study.ipynb    the full study, top to bottom
  requirements.txt        pinned library versions that install on Python 3.12
  README.md              this file


Where the data must be

The notebook reads MLNN_assignment_data_2026A.xlsx from a folder called data that sits next to this folder, so the layout is:

  project/
    data/
      MLNN_assignment_data_2026A.xlsx
    study/                (this folder, any name works)
      diabetes_study.ipynb
      README.md
      requirements.txt

Every path the notebook uses or prints is relative to this folder.


Setting up

Use Python 3.12. From inside this folder, install the libraries with:

  Install the versions listed in requirements.txt into the environment used by the python3 kernel.

The pins have ready made wheels for Python 3.12 on Windows, on Linux with glibc 2.28 or newer, and on Apple Silicon Macs running macOS 14 or newer.


Running the whole notebook in place

From inside this folder, run:

  long_opt=$(printf '\055\055')
  jupyter nbconvert "${long_opt}to" notebook "${long_opt}execute" "${long_opt}inplace" "${long_opt}ExecutePreprocessor.kernel_name=python3" diabetes_study.ipynb

This executes every cell in order with the python3 kernel and saves the outputs back into diabetes_study.ipynb itself.


How the data is split

There are two separate outer cuts of all records, 83/17 and 67/33, each holding out its own test part. Both use seed 701, so the smaller test part sits inside the larger one, and the notebook prints how many records the two test parts share. Inside each cut, 20 percent of the development part is held back as that cut's curve hold, and the rest is its fit part. Duplicate records always stay together in one part. The curve hold share is the CURVE_SHARE setting in the second code cell.


What a run produces

  charts/                   every chart as a PNG at 300 dots per inch
  results_summary.json      the numbers behind the study

The charts are:

  01_class_balance.png
  02_outcome_violins.png
  03_pearson_lower_triangle.png
  04_positive_rate_glucose_by_pregnancy.png
  05_confusion_83_17_rf_basic.png, 05_confusion_83_17_rf_tuned.png, 05_confusion_83_17_xgb_basic.png, 05_confusion_83_17_xgb_tuned.png
  05_confusion_67_33_rf_basic.png, 05_confusion_67_33_rf_tuned.png, 05_confusion_67_33_xgb_basic.png, 05_confusion_67_33_xgb_tuned.png
  06_trees_83_17_rf_basic.png, 06_trees_83_17_rf_tuned.png, 06_boosting_rounds_83_17_xgb_basic.png, 06_boosting_rounds_83_17_xgb_tuned.png
  06_trees_67_33_rf_basic.png, 06_trees_67_33_rf_tuned.png, 06_boosting_rounds_67_33_xgb_basic.png, 06_boosting_rounds_67_33_xgb_tuned.png
  07_feature_ranks_83_17.png, 07_feature_ranks_67_33.png
  08_age_error_curve_83_17.png, 08_age_error_curve_67_33.png

The exploratory charts, numbers 01 to 04, use the fit part of the 83/17 cut, except the class balance chart, which uses all records.

results_summary.json is strict JSON. Any value that is not a finite number is written as null, and there are no timing fields, so two runs with the same data and the same library versions give an identical file.


Settings worth knowing

The random seed is 701 everywhere. Both models and every search use a single job. XGBoost uses log loss as its evaluation metric and is given both its job setting and an explicit thread count of one. No class weights are used. Each cut gets its own searches of 25 candidates per model on five shuffled group stratified folds of that cut's fit part only, which makes eight fits in all, and each fit is scored once on the test part of its own cut.
