In our experiment, we extracted [32 features](https://github.com/Nik0l/UTemPro/wiki/Features-for-Experiment) from Stack Overflow data dump. We estimated the time complexity of these features as well as empirically measured the time required to extract these features. Then, we sorted the features into four groups:

- raw light (User) features, 
- easy light (NLP) features, 
- hard light spatio-temporal (ST) features,
- hard light tag (TAG) features

Next, we ran three offline and four online learning algorithms in order to build a model for predicting users' question response time. The prediction task was formulated as a binary classification task. 

We measured the training time of the models for all the three offline and four online learning algorithms. We used different sets of the features in order to estimate how each set contributes to the accuracy of the prediction.

As a result, we discussed how the features and the machine learning set-up influenced the efficiency of the prediction.

[Back](https://github.com/Nik0l/UTemPro/wiki)