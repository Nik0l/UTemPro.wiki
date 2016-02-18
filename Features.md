All features can be divided into two categories:

1. _Raw_ _features_ - the features which are available in a dataset;
2. _Easy_ _features_ - the features which are calculated from the raw features;

For _Stack_ _Overflow_ we extracted the following features:

1. **U_QUESTIONS**: The total number of questions asked by a user;
2. **U_ANSWERS**: The total number of answers given by a user;
3. **U_VIEWS**: The total number of user's profile views by other users; (Users -> Views)
4. **U_A_ACCEPTED_BY_OTHERS**: The number of user's answers accepted by others;
5. **U_REPUTATION**: The reputation of the user; (User -> Reputation)
6. **U_UPVOTES**: The number of times a user was upvoted by others; (Users -> UpVotes)
7. **U_DOWNVOTES**: The number of times a user was downvoted by others; (Users -> DownVotes)
8. **LOCATION**: The location of a user;
9. **LAT**: User's latitude;
10. **LON**: User's longitude;
11. **TIME_ZONE**: User's time zone;
12. **DAYS_ON_SITE**: The number of days a user has been registered; (Users -> CreationDate)
13. **TIME_ANS_AV**: The average answering time for user's questions
14. **P_U_MONTH**: A vector with _12_ entries: each entry is the number of posts for each month in last year;
15. **P_U_HOUR**: A vector with _24_ entries: each entry is the average number of posts for each hour;
16. **Q_LAST_WEEK**: The number of questions asked by a user during a time interval (last week);
17. **Q_LAST_MONTH**: The number of answers given by a user during a time interval (last week);
18. **TITLE_LENGTH**: The length of the question title in chars;
19. **BODY_LENGTH**: The length of the question body in chars;
20. **WH_TITLE**: The number of 'wh' words in the title;
21. **WH_BODY**: The number of 'wh' words in the body;
22. The number of active verbs in the question title;
23. The number of active verbs in the question body;
24. The number of times a user mentioned himself or themselves (for example, 'we', 'me', 'I' etc.);
25. The number of _url_ links in the body;
26. The number of images in the body;
27. The total number of times a question was viewed;
28. The number of tags a question was tagged with;
29. The popularity of the tags a question is tagged with;
30. The number of popular tags a question is tagged with;
31. The 'togetherness' if tags a question is tagged with;
32. The number of comments for a question during a time interval (last day).

[Home](https://github.com/Nik0l/UTemPr/wiki)