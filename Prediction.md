After all [32 features](https://github.com/Nik0l/UTemPr/wiki/Features-for-Experiment) were extracted, we performed several experiments:

1. Varying features:

   - 'Raw and easy light' (RL) features: user features 1-7,12,27, NLP features 18-26, and the feature 28.
   - Spatio-temporal (ST) features: 8-11,13-17,32.
   - Tag (TAG) features: 29,30,31.

These features are represented as a variable 

``feature_sets = ['RL', 'NOTAGS', 'NOSTEMP', 'all']`` 

where 'RL' are the features 1-7, 12, 27, 18-26, and 32. 'NOTAGS' - all features except 29-31. 'NOSTEMP' - all features except 8-11, 13-17, 32.

2. Varying _ML_ algorithms: 
There are five _offline_ classifiers:
   - SVM
   - DT
   - DBN
   - kNN
   - LR
 and three _online_classifiers_:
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

3. Varying learning modes:
   - online
   - mini-batch
   - full batch

``dfres = runExpNtimes(df, feature_sets, classifiers, repetitions=10)``

[Home](https://github.com/Nik0l/UTemPr/wiki)
