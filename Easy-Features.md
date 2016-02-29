The 'Easy' features are extracted by running the method ``ExtractUserFeatures(c)`` where ``c`` is the connector to a sqlite database.

This method extracts features from the database one by one and then saves them to csv files. For example, for the number of questions per user:
```
...
quest_per_user = query.QuestPerUser(c)
util.save_to_csv(quest_per_user, header['quest_per_user'], 'quest_per_user.csv')
...
````

[Back]()
