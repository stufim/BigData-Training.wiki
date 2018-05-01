Welcome to the BigData-Training wiki!
# Hive

## What hive is?
* hive was developed by Facebook
* designed to enable easy data summarization
* ad-hoc querying and analyzing large volumes of data
* hive has **HSQL** querying language which is based on **SQL**

## What hive is not?
* hive is not designed for on-line data transaction
* hive does not allow real-time data queries and row level updates
* it is just best for a batch job for a large amount of data (like web logs)

## Simple hive queries
SELECT * from t WHERE t.c = 'xzy';
***
