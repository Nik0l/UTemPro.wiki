_Type_: Integer

We calculated this feature for every question with at least one accepted answer. Each question _q_ has an attribute _DateCreated_ and the information on the first accepted answers _a_ which also has the attribute _DateCreated_. Thus, we calculated user's response time:

`SecondsToAcceptedAnswer = a.DateCreated - q.DateCreated (in seconds)`

This is the feature we used for prediction. We formulated the prediction task as a binary classification task. We transformed the column with _SecondsToAcceptedAnswer_ to a column with a binary label for the prediction _TIME_CL_ = {0, 1}:

`if (SecondsToAcceptedAnswer > T_MEDIAN) 
     TIME_CL = 1
 else 
     TIME_CL = 0`

Then we used the first [32 features](https://github.com/Nik0l/UTemPr/wiki/Features-for-Experiment) to predict the label _TIME_CL_


[Back to features](https://github.com/Nik0l/UTemPr/wiki/Features-for-Experiment)