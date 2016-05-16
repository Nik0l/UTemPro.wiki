This framework allows fast prototyping of prediction tasks of human behavior on the web. 

As an example, we used _Stack_ _Overflow_, _Twitter_ and _Facebook_ datasets to show how to extract and design [features](https://github.com/Nik0l/UTemPr/wiki/Features-for-Experiment) and then use them for [predicting](https://github.com/Nik0l/UTemPr/wiki/Prediction) human behavior. As a prediction task, we considered:

- predicting users' question response time;
- predicting the type of an interaction (tweet, retweet, answer to a question);
- predicting users who will be involved into an interaction.

There is a step-by-step [instruction](https://github.com/Nik0l/UTemPr/wiki/Instruction) how to extract the features and then run machine learning experiments.

## Basic Concepts

This framework considers a scenario when a user has large datasets for analysis. The workflow of working with these datasets is as follows:

- Place your data in a database (for example, an SQL database)
- Perform simple data analysis using SQL queries
- For complex data analysis:
   *  Extract some data from your SQL database into a csv table
   *  Use python libraries such as numpy, pandas, and other for complex analysis of these extracted csv tables. This stage involves various model transformations, for example, constructing an interaction graph and then extracting properties of that graph as features for a prediction task

In cases when you have billions of rows then the first step will be to write and run an optimized SQL query for the database. Then you can extract some data (for example, millions of rows) from the SQL database into a csv file fairly quickly. Finally, you can use the flexibility and agility of Python for analysis of the extracted data.

[Home](https://github.com/Nik0l/UTemPr/wiki)