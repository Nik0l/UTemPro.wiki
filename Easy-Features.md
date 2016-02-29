The `Easy' features are extracted by running the following methods:
````
ExtractUserFeatures(c):
   quest_per_user = query.QuestPerUser(c)
   util.save_to_csv(quest_per_user, header['quest_per_user'], 'quest_per_user.csv')
   answer_per_user = query.AnsPerUser(c)
   util.save_to_csv(answer_per_user, header['answer_per_user'], 'answer_per_user.csv')
   posts_per_user = query.PostsPerUser(c)
   util.save_to_csv(posts_per_user, header['posts_per_user'], 'posts_per_user.csv')
   users_stats = query.UsersStats(c)
   util.save_to_csv(users_stats, header['users_stats'], 'users_stats.csv')
   users_av_ans_time = query.UsersAvAnsTime(c)
   util.save_to_csv(users_av_ans_time, header['users_av_ans_time'], 'users_av_ans_time.csv')
````
Where ``c`` is the connector to a sqlite database.

