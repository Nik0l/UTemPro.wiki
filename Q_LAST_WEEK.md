Type: Integer

The number of questions asked by a user during the last week.

Example: 
````
activities = activityWeek(posts)
df_week = pd.DataFrame(activities, columns=['UserId', 'Q_LAST_WEEK', 'A_LAST_WEEK'])
````

[Back to features](https://github.com/Nik0l/UTemPr/wiki/Features-for-Experiment)