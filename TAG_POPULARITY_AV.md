Type: Integer

``TAG_POPULARITY_AV`` is the aggregated popularity of all tags a question is tagged with. The popularity of each tag corresponds to its occurrence in all the questions asked so far. For example if a tag _x_ appeared more than 100 times in different questions, then its popularity is `3`. If less than 100 and more than 50 then `2` and `1` otherwise. Then the popularity of all tags is added:

````
def TagsNumPop(tags, pop_table):
   num_pop = 0
   score = [25, 50, 100]
   for tag in tags:
      ind = pop_table['Tags'][pop_table['Tags'] == tag].index.tolist()[0]
      if pop_table['occurrence'][ind] > score[2]: # a very popular tag
         num_pop = num_pop + 3
      elif pop_table['occurrence'][ind] > score[1]: # a moderately popular tag
         num_pop = num_pop + 2
      elif pop_table['occurrence'][ind] > score[0]: # just a popular tag
         num_pop = num_pop + 1
   return num_pop
````

[Back to features](https://github.com/Nik0l/UTemPr/wiki/Features-for-Experiment)
