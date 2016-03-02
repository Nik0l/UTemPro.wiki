The 'Easy' features are extracted by running the method ``extractEasyFeatures(c)`` where ``c`` is the connector to a sqlite database.

This method extracts features from the database one by one and then saves them to csv files. For example, for the number of questions per user:
```
...
quest_per_user = pd.DataFrame(query.questPerUser(c), columns=header['quest_per_user'])
quest_per_user.to_csv(DIR + 'quest_per_user.csv', index=False)
...
````

[Back](https://github.com/Nik0l/UTemPro/wiki/Instruction)
