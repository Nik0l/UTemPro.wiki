_Type_: Integer

We calculated this feature for every question with at least one accepted answer. Each question _q_ has an attribute _DateCreated_ and the information on the first accepted answers _a_ which also has the attribute _DateCreated_. Thus, we calculated user's response time:

code``
SecondsToAcceptedAnswers = a.DateCreated - q.DateCreated (in seconds)
code''

The number of seconds passed since a question was asked to the moment when the first accepted answer was received. This is the feature we used for prediction.