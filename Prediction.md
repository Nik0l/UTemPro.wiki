After all [32 features](https://github.com/Nik0l/UTemPr/wiki/Features-for-Experiment) were extracted, we performed several experiments (see ``ExperimentPaper.py``):

# Varying features:

   - 'Raw and easy light' (RL) features: user features 1-7,12,27, NLP features 18-26, and the feature 28.
   - Spatio-temporal (ST) features: 8-11,13-17,32.
   - Tag (TAG) features: 29,30,31.

These features are represented as a variable 

``feature_sets = ['RL', 'NOTAGS', 'NOSTEMP', 'all']`` 

Where 'RL' are the features 1-7, 12, 27, 18-26, and 32. 'NOTAGS' - all features except 29-31. 'NOSTEMP' - all features except 8-11, 13-17, 32.

# Varying _ML_ algorithms: 
There are five _offline_ classifiers:
   - SVM
   - DT
   - DBN
   - kNN
   - LR

And three _online_ classifiers:
   - SGD
   - Perceptron
   - Passive-Aggressive

These classifiers are stored in a dictionary:
````
classifiers = dict(
    online=onlineML.getOnlineClassifiers(),
    offline=offlineML.getOfflineClassifiers(df.shape[1])
)
````
Where ``df.shape[1]`` is the number of features.

# Varying learning modes:
   - online
   - mini-batch
   - full batch

Finally, all the variations for features, algorithms and learning modes were run 10 times:

``dfres = runExpNtimes(df, feature_sets, classifiers, repetitions=10)``

[Home](https://github.com/Nik0l/UTemPr/wiki)
