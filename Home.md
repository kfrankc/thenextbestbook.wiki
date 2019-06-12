# thenextbestbook

DATA 515A Project - Spring 2019

Finding new books to read isn’t always easy. Looking at the size of libraries and some bookstores, it’s hardly surprising that there’s a lot of bad stuff circulating as well. Until recently, we limited ourselves to word of mouth and the tedious business of reading the back of every book on the shelves.

This project aims to build a recommendation engine to help you find your next best book.

## Links to the dataset

Amazon Dataset: http://jmcauley.ucsd.edu/data/amazon/index.html

Goodreads Dataset: https://sites.google.com/eng.ucsd.edu/ucsdbookgraph/home

## Setup
Before setting up the components, install all necessary dependencies

From the root directory of the project run 
```bash
pip install -r requirements.txt
```

**thenextbestbook** has five components. Architecture below:

![](https://raw.githubusercontent.com/kfrankc/thenextbestbook/master/docs/system_architecture.png)

The following links details the setup process for each component

1. [Extract Transform Load](https://github.com/kfrankc/thenextbestbook/wiki/ETL)
2. [Database](https://github.com/kfrankc/thenextbestbook/wiki/Database-(Mongo))
3. [Recommendation Engine](https://github.com/kfrankc/thenextbestbook/wiki/Recommendation-Engine)
4. [Flask Web App](https://github.com/kfrankc/thenextbestbook/wiki/Flask---Web-App)
5. [UI](https://github.com/kfrankc/thenextbestbook/wiki/UI)  

## [About Us](https://github.com/kfrankc/thenextbestbook/wiki/About-us)