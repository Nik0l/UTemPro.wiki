For our experiments we extracted the following features from _Stack_ _Overflow_:

1. [**U_QUESTIONS**](https://github.com/Nik0l/UTemPr/wiki/U_QUESTIONS): The total number of questions asked by a user;
2. [**U_ANSWERS**](https://github.com/Nik0l/UTemPr/wiki/U_ANSWERS): The total number of answers given by a user;
3. [**U_VIEWS**](https://github.com/Nik0l/UTemPr/wiki/U_VIEWS): The total number of user's profile views by other users; (Users -> Views)
4. [**U_A_ACCEPTED_BY_OTHERS**](https://github.com/Nik0l/UTemPr/wiki/U_A_ACCEPTED_BY_OTHERS): The number of user's answers accepted by others;
5. [**U_REPUTATION**](https://github.com/Nik0l/UTemPr/wiki/U_REPUTATION): The reputation of the user; (User -> Reputation)
6. [**U_UPVOTES**](https://github.com/Nik0l/UTemPr/wiki/U_UPVOTES): The number of times a user was upvoted by others; (Users -> UpVotes)
7. [**U_DOWNVOTES**](https://github.com/Nik0l/UTemPr/wiki/U_DOWNVOTES): The number of times a user was downvoted by others; (Users -> DownVotes)
8. [**LOCATION**](https://github.com/Nik0l/UTemPr/wiki/LOCATION): The location of a user;
9. [**LAT**](https://github.com/Nik0l/UTemPr/wiki/LAT): User's latitude;
10. [**LON**](https://github.com/Nik0l/UTemPr/wiki/LON): User's longitude;
11. [**TIME_ZONE**](https://github.com/Nik0l/UTemPr/wiki/TIME_ZONE): User's time zone;
12. [**DAYS_ON_SITE**](https://github.com/Nik0l/UTemPr/wiki/DAYS_ON_SITE): The number of days a user has been registered; (Users -> CreationDate)
13. [**TIME_ANS_AV**](https://github.com/Nik0l/UTemPr/wiki/TIME_ANS_AV): The average answering time for user's questions
14. [**P_U_MONTH**](https://github.com/Nik0l/UTemPr/wiki/P_U_MONTH): A vector with _12_ entries: each entry is the number of posts for each month in last year;
15. [**P_U_HOUR**](https://github.com/Nik0l/UTemPr/wiki/P_U_HOUR): A vector with _24_ entries: each entry is the average number of posts for each hour;
16. [**Q_LAST_WEEK**](https://github.com/Nik0l/UTemPr/wiki/Q_LAST_WEEK): The number of questions asked by a user during a time interval (last week);
17. [**A_LAST_MONTH**](https://github.com/Nik0l/UTemPr/wiki/A_LAST_MONTH): The number of answers given by a user during a time interval (last week);
18. [**TITLE_LENGTH**](https://github.com/Nik0l/UTemPr/wiki/TITLE_LENGTH): The length of the question title in chars;
19. [**BODY_LENGTH**](https://github.com/Nik0l/UTemPr/wiki/BODY_LENGTH): The length of the question body in chars;
20. [**WH_TITLE**](https://github.com/Nik0l/UTemPr/wiki/WH_TITLE): The number of 'wh' words in the title;
21. [**WH_BODY**](https://github.com/Nik0l/UTemPr/wiki/WH_BODY): The number of 'wh' words in the body;
22. [**VERBS_TITLE**](https://github.com/Nik0l/UTemPr/wiki/VERBS_TITLE): The number of active verbs in the question title;
23. [**VERBS_BODY**](https://github.com/Nik0l/UTemPr/wiki/VERBS_BODY): The number of active verbs in the question body;
24. [**SELF_REF_BODY**](https://github.com/Nik0l/UTemPr/wiki/SELF_REF_BODY): The number of times a user mentioned himself or themselves (for example, 'we', 'me', 'I' etc.);
25. [**URL_BODY**](https://github.com/Nik0l/UTemPr/wiki/URL_BODY): The number of _url_ links in the body;
26. [**IMG_BODY**](https://github.com/Nik0l/UTemPr/wiki/IMG_BODY): The number of images in the body;
27. [**Q_VIEWS**](https://github.com/Nik0l/UTemPr/wiki/Q_VIEWS): The total number of times a question was viewed;
28. [**NUM_TAGS**](https://github.com/Nik0l/UTemPr/wiki/NUM_TAGS): The number of tags a question was tagged with;
29. [**TAG_POPULARITY_AV**](https://github.com/Nik0l/UTemPr/wiki/TAG_POPULARITY_AV): The popularity of the tags a question is tagged with;
30. [**NUM_POP_TAGS**](https://github.com/Nik0l/UTemPr/wiki/NUM_POP_TAGS): The number of popular tags a question is tagged with;
31. [**TAG_SPECIFICITY**](https://github.com/Nik0l/UTemPr/wiki/TAG_SPECIFICITY): The 'togetherness' of tags a question is tagged with;
32. [**P_NUM_LAST_DAY**](https://github.com/Nik0l/UTemPr/wiki/P_NUM_LAST_DAY): The number of comments for a question during a time interval (last day).

33. [**SecondsToAcceptedAnswer**](https://github.com/Nik0l/UTemPr/wiki/SecondsToAcceptedAnswer): The number of seconds passed since a question was asked to the moment when the first accepted answer was received. This is the feature we used for prediction.

[Home](https://github.com/Nik0l/UTemPr/wiki)