1. [Download](https://archive.org/details/stackexchange) _xml_ files from _Stack_ _Overflow_ website;
2. Create sqlite database by running all import*.py scripts in /db;
3. Extract ['Easy' features](https://github.com/Nik0l/UTemPro/wiki/Easy-Features) by running the method ``extractEasyFeatures()`` in FeatureExtractor.py;
4. Extract ['Hard' features](https://github.com/Nik0l/UTemPro/wiki/Hard-Features) by running the method ``extractHardFeatures()`` in FeatureExtractor.py;
5. [Merge all the features and normalize the data](https://github.com/Nik0l/UTemPro/wiki/Merge) - run the method ``prepareForExp()`` in MergeFeatures.py

Now you have a csv file for running machine learning experiments - the file _normMLa.csv_

6. Run ``ExperimentPaper.py`` in /ML

The results are saved to files "results1.csv" and "results2.csv" in the same folder (/ML).

[Home](https://github.com/Nik0l/UTemPro/wiki)