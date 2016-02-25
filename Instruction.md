1. [Download](https://archive.org/details/stackexchange) _xml_ files from _Stack_ _Overflow_ website;
2. Create sqlite database by running all import*.py scripts in /db;
3. Extract 'Easy' features by running the script QueryDB.py;
4. Extract 'Hard' features by running the script FeatureExtractor.py;
5. Merge all the features - run the script MergeFeatures.py

Since the steps 1-5 take long time, we uploaded the file which is the result of these steps to [dataML.csv]().

Now you have a csv file for running machine learning experiments - the file _DataML.csv_

6. Run machinelearning.py in /ML

The results are saved to the folder _Results_