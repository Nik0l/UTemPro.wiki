Type: Float

``TAG_SPECIFICITY =  prob_xy / (prob_x * prob_y)``

Where ``prob_x`` is the probability of a tag _x_ to appear in the questions.

``prob_x = num_occ_x / total_tags``

``prob_y = num_occ_y / total_tags``

``prob_xy = num_occ_xy / total_tags``

Where ``num_occ_x`` is the number of times the tag _x_ was used in tagging all questions, ``num_occ_y`` is the number of times the tag _y_ was used, and ``num_occ_xy`` is the number of times the tags _x_ and _y_ appeared together in a same question. The number of all tags is ``total_tags``.

[Back to Features](https://github.com/Nik0l/UTemPro/wiki/Features-for-Experiment)