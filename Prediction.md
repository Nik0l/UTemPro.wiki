After all [32 features](https://github.com/Nik0l/UTemPr/wiki/Features-for-Experiment) were extracted, we performed several experiments:

1. Varying features:

   - User features: 1-7,12,27
   - NLP features: 18-26
   - Spatio-temporal (ST) features: 8,9,10,11,13,14,15,16,17,32
   - Tag (TAG) features: 28,29,30,31

These features were combined into a variable ``feature_sets = ['RL', 'NOTAGS', 'NOSTEMP', 'all']``

2. Varying _ML_ algorithms: 
   - SVM
   - DT
   - DBN
   - kNN
   - LR

3. Varying learning modes:
   - online
   - mini-batch
   - full batch

``dfres = runExpNtimes(df, feature_sets, classifiers, repetitions=10)``

[Home](https://github.com/Nik0l/UTemPr/wiki)
