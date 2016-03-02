1. [Download](https://archive.org/details/stackexchange) _xml_ files from _Stack_ _Overflow_ website;
2. Create sqlite database by running all import*.py scripts in /db;
3. Run ``ExperimentPaper.py script in /ML folder. This script does the following:

   3a. Extracts ['Easy' features](https://github.com/Nik0l/UTemPro/wiki/Easy-Features) by running the method ``extractEasyFeatures()`` in FeatureExtractor.py;

   3b. Extracts ['Hard' features](https://github.com/Nik0l/UTemPro/wiki/Hard-Features) by running the method ``extractHardFeatures()`` in FeatureExtractor.py;

   3c. [Merges all the features and normalizes the data](https://github.com/Nik0l/UTemPro/wiki/Merge) - run the method ``prepareForExp()`` in MergeFeatures.py;

   3d. Performs online and offline predictions.

The results are saved to files "results_algorithms.csv" and "results_features.csv" in the folder (/results).

[Home](https://github.com/Nik0l/UTemPro/wiki)