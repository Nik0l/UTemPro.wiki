1. [Download](https://archive.org/details/stackexchange) _xml_ files from _Stack_ _Overflow_ website;
2. Create sqlite database by running all import*.py scripts in /db;
3. Run ``ExperimentPaper.py`` script in /ML folder. This script does the following:

   3a. Extracts ['Easy' features](https://github.com/Nik0l/UTemPro/wiki/Easy-Features) by running the method ``extractEasyFeatures()`` in the method ``extractForML()``;

   3b. Extracts ['Hard' features](https://github.com/Nik0l/UTemPro/wiki/Hard-Features) by running the method ``extractHardFeatures()`` in the method ``extractForML()``;

   3c. [Merges all the features and normalizes the data](https://github.com/Nik0l/UTemPro/wiki/Merge) - the methods ``mergeAll()`` and ``normalize()``;

   3d. Performs online and offline predictions [``run_ML()``](https://github.com/Nik0l/UTemPro/wiki/Prediction).

The results are saved to files "results_algorithms.csv" and "results_features.csv" in the folder (/results).

[Home](https://github.com/Nik0l/UTemPro/wiki)