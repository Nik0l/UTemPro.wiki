The following functions extract features:

ExtractUserFeatures(c)

- Extract features 1, 2, 3

Also, this function extracts USERS_AV_ANS_TIME which later on is transformed to a binary label {0,1}:

'0' is assigned to USERS_AV_ANS_TIME < TIME_MEDIAN

'1' is assigned to USERS_AV_ANS_TIME >= TIME_MEDIAN 

Where TIME_MEDIAN is the median answering time, 26 minutes.