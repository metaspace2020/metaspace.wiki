Engine contains several components, mainly connected by a RabbitMQ message bus:


<img src="https://raw.githubusercontent.com/metaspace2020/metaspace/LachlanStuart-docs/docs/Engine%20Layout.drawio.svg" alt="Engine layout diagram"></img>

*(NOTE: This can be edited - grab the raw file from [/docs/Engine Layout.drawio.svg](https://github.com/metaspace2020/metaspace/blob/master/docs/Engine%20Layout.drawio.svg) and edit it in https://app.diagrams.net/)*

# API

API is mainly a bridge for sm-graphql to talk with the Python codebase. 

* Most simple requests are handled directly (e.g. optical image upload and calculating isotopic peaks for webapp's Diagnostics view)
* Most complex requests are added to one of the processing queues to be handled by a daemon. Sometimes some pre-processing is done in API. E.g. Dataset creation - API saves the DB record before enqueuing an annotation message.

# Update Daemon / Update Queue

The Update Daemon performs several functions, all are triggered by Update Queue messages:

* (Re-)**index** a dataset and annotations in ElasticSearch
* Partially **update** a dataset and annotations in ElasticSearch, e.g. to change a metadata field without adding/removing any annotations. This is much faster than a full reindex
* **Classify off-sample** images. This downloads images from unclassified annotations, sends them to the off-sample daemon, then writes the results back to the database. 

The Update Daemon runs multiple threads (usually 4), each can process 1 message at a time.

# (Spark) Annotate Daemon / Annotate Queue / Cluster Auto-Start Daemon

When a message is added to the annotate queue:
1. Cluster Auto-Start detects the message without consuming it, and starts the Spark cluster if it's not already running
2. The Spark cluster starts Annotate Daemon
3. Annotate daemon processes the message:
    1. it sets a `cluster-busy: yes` lock in Redis
    2. it fetches the dataset information from postgres/S3
    3. it sets the dataset status to "Processing" (including sending an `UPDATE` message to the Update queue)
    4. it runs the annotation pipeline against the dataset
    5. it saves the results to postgres/S3
    6. it adds an `INDEX` message and a `CLASSIFY_OFFSAMPLE` message to the Update queue
    7. it releases the lock by setting `cluster-busy: no` in Redis
4. Cluster Auto-Start waits for the queue to become empty AND for `cluster-busy: no` then destroys the Spark cluster.

When running in a development docker setup, Cluster Auto-Start isn't used at all. Annotate Daemon runs continuously.

# Lithops Daemon / Lithops Queue

This daemon listens to the Lithops Queue and processes messages one-at-a-time. It is parallelized by running multiple instances of the Daemon, managed via supervisor.

Lithops has historically had crashing/memory leak issues, so this daemon is configured to kill itself after every failed annotation, or after running for 24 hours. Supervisor restarts it after it exits.

