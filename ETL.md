## Description

The ETL module is responsible for extracting data from Amazon and Goodreads data sources, performing transformations and storing it back as JSON files on disk. All relevant modules are stored under [`thenextbestbook/etl`](https://github.com/kfrankc/thenextbestbook/blob/master/thenextbestbook/etl). 
The ETL module uses [pyspark](https://spark.apache.org/docs/latest/api/python/index.html) and spark's in built [SparkSQL](https://spark.apache.org/sql/) library

## Setup

Download the datasets provided in the README file and store them in [`etl/data`](https://github.com/kfrankc/thenextbestbook/blob/master/thenextbestbook/etl/data) folder. 

Run the following spark jobs 

```bash
spark-submit etl/etl_goodreads_script.py
```

```bash
spark-submit etl/etl_amazon_script.py
```

This will generate `books_with_authors.json` and `ratings_and_reviews.json` files in the data folder

## Project structure

* [`etl/etl_goodreads.py`](https://github.com/kfrankc/thenextbestbook/tree/master/thenextbestbook/etl/etl_goodreads.py) and [`etl/etl_amazon.py`](https://github.com/kfrankc/thenextbestbook/tree/master/thenextbestbook/etl/etl_amazon.py) are the classes used to perform the necessary ETL jobs. The classes create a spark context upon object creation and have methods to run relevant SQL queries on the dataframe.

* [`etl/etl_amazon_script.py`](https://github.com/kfrankc/thenextbestbook/tree/master/thenextbestbook/etl/etl_amazon_script.py) and [`etl/etl_goodreads_script.py`](https://github.com/kfrankc/thenextbestbook/tree/master/thenextbestbook/etl/etl_goodreads_script.py) these are the spark jobs that run the actual ETL processes

* [`etl/merge_json.py`](https://github.com/kfrankc/thenextbestbook/tree/master/thenextbestbook/etl/merge_json.py) is used to merge the ratings and reviews data from goodreads and amazon. 

* [`etl/tests`](https://github.com/kfrankc/thenextbestbook/tree/master/thenextbestbook/etl/tests) contains the necessary test cases


