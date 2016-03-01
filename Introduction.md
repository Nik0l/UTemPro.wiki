This framework allows fast prototyping of prediction tasks of human behavior on the web. 

As an example, we used _Stack_ _Overflow_ dataset to show how to extract and design [features](https://github.com/Nik0l/UTemPr/wiki/Features-for-Experiment) and then use them for [predicting](https://github.com/Nik0l/UTemPr/wiki/Prediction) human behavior. As a prediction task, we considered predicting users' question response time. 

There is a step-by-step [instruction](https://github.com/Nik0l/UTemPr/wiki/Instruction) how to extract the features and then run machine learning experiments.

## Basic Concept

This framework considers a scenario when a user has large datasets of human communication activities. The workflow of working with this data is as follows:

- Place your data in a database (for example, an SQL-friendly database)
- Extract some data from your SQL database into a csv table
- Perform simple data analysis using SQL queries
- For complex data analysis use pandas and other python libraries over the extracted csv tables

In cases when you have billions of rows then first step will be to write and run an optimized SQL query other the database. Then one can extract some data (for example, millions of rows) from the SQL database into a csv file fairly quickly. Finally, use Python flexibility and agility for the analysis of the extracted data.

[Home](https://github.com/Nik0l/UTemPr/wiki)