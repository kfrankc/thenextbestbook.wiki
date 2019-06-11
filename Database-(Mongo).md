# Description

We use [MongoDB](https://www.mongodb.com/what-is-mongodb) for our database solution. It is a NoSQL, schema-less document db ideal for projects of large size.

# Setup

1. Primary Cluster is setup through MongoDB's cloud database service [Atlas'](https://www.mongodb.com/cloud/atlas). For the purposes of the proof-of-concept app, the M30 cluster is chosen.
2. [mongo_import.sh](https://github.com/kfrankc/thenextbestbook/tree/master/thenextbestbook/etl/mongo_import.sh)
3. `python [mongo_setup.py]`(https://github.com/kfrankc/thenextbestbook/tree/master/thenextbestbook/etl/mongo_setup.sh)