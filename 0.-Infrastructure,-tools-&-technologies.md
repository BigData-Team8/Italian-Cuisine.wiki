## System’s infrastructure
We built up a remote shared environment with the aim to coordinate and share our work, to execute some stages of the pipeline, also hosting some services (e.g. the API layer). The environment is composed of 3 virtual machines (equipped with GNU/Linux Debian 10 Buster) hosted on a small Proxmox Virtual Environment cluster (4 physical machines). Each virtual machine has 4 virtual CPU cores, 8GB of RAM and 20GB of secondary storage on SSD disk. Each server is easily accessible from remote through a VPN connection.

### Design decision
Why did we decide to implement and configure and deploy applications and services from scratch? 

The first reason is purely of a learning nature. We have knowledge of managing GNU/Linux server and network architectures, so we happily accepted the challenge. We are aware of any limitations, both in terms of available computational resources, and in terms of any configuration inefficiency. However, it seemed like a small price to pay in order to touch the infrastructural component directly.
The second reason, however, concerns the absence of the Apache suite applications that we decided to use for free accessible in the cloud as a service. The only exception is Kafka: [Cloud Karafka](https://www.cloudkarafka.com/) offers a free plan composed by max 5 topics, max 10MB per topic, max 28 days retention; nevertheless we needed more resources.

![Environment](https://user-images.githubusercontent.com/8920828/90496591-52b86d00-e146-11ea-9dc5-8e155a193482.png)

## Apache Nutch
We initially tried to approach the crawling/scraping activity from almost 2 perspectives. We firstly used [Octoparse](https://www.octoparse.com/) a free and powerful Web scraping tool, highly configurable through a graphical user interface. At the same time we did some tests with [Scrapy](https://scrapy.org/), a free and open-source Web-crawling framework written in Python. However, we finally opted to use Apache Nutch, a stable, production ready Web crawler, highly extensible and scalable: today it is often called "the gold standard of web crawling". Nutch can run as a standalone instance on independent machines (the solution that we used), but gains a lot of its strength from running in a Hadoop cluster. Its large adoption, the wide availability of plugins and the high flexibility in terms of integration with other services (e.g. Apache Solr, Apache Kafka, etc.), are the main reasons we chose Apache Nutch for our project.

* **Decoupling.** Basically Apache Nutch performs the crawling activity only; it means that the scraping activity can be delegated to a separated stage of the pipeline (exactly as we did).
* **Integrability.** Apache Nutch comes with a wide set of plugins to communicate with external services (e.g. writes crawled data to a specific indexing backends such as Apache Solr, Elasticsearch, etc).
* **Extensibility.** Plugins allow anyone to extend the functionality of Nutch simply by writing their own implementation of a given interface. We wrote our own plugins (in Java) in order to extract the raw HTML content of each crawled page, also supporting its publishing on a Kafka topic.

## Apache Solr
Solr is an open source full text search framework. With Solr we can search pages acquired by Nutch. We did not use all its potential; in particular, our main use cases were the monitoring of crawling activities, the full-text search for diagnostic and data exploratory purposes. Apache Nutch supports Solr out-the-box, simplifying Nutch-Solr integration.
Solr comes with a REST-like JSON APIs that make it easy to use from any programming language and a Web-based UI.

![Apache_Solr_GZ](https://user-images.githubusercontent.com/8920828/90491363-1e41b280-e140-11ea-9a59-34a979d87a13.png)

## Apache Kafka
Apache Kafka is an open-source stream-processing software. We adopted this solution also due to its integrability with Apache Nutch. The Web crawling activity is published (indexed) by Nutch to a Kafka topic, allowing the next pipeline stage (the scraping activity, in our case) to subscribe to the stream of records in order to consume the raw data.

Using all 3 Debian Linux virtual machines available in our Proxmox environment, we experimented with the deployment of a Kafka cluster. It was quite hard in terms of configuration, but we finally ended-up with a real fault-tolerance distributed streaming platform. We switched off the retention period deadline (the default value is 1 week), stretching the durability into persistency. It allowed us to use Kafka as an intermediate layer of persistence during the 3 months working period and, most of also, to "move" the data between the various stages of the pipeline.

In order to graphically explore the content of the Kafka cluster we used the Web UI "Kafdrop" even if most of the communication was performed with the Kafka's command line tools and, programmatically, with Python.

![Kafdrop_head](https://user-images.githubusercontent.com/8920828/90494265-9a89c500-e143-11ea-8b95-19b23eff28da.png)
![Kafdrop_topics](https://user-images.githubusercontent.com/8920828/90494279-9d84b580-e143-11ea-81e2-f293a05efdac.png)

## Ad-hoc Python programming and third-party libraries
We decided to develop almost the whole stages of our pipeline directly in Python, thanks to its versatility and the wide availability of libraries and tools. This means that each stage of the pipeline is composed by one single or, most frequently, a set of Python scripts. We do not create an automatic chain of execution between the various scripts. It means that for the computation of each task a specific script (or a set of them) has to be manually run. At the same, the execution environment (e.g. the Apache services that we deployed) has to be perfectly tuned in order to correctly fits with the tasks that have to be perfomed.

Here is a brief overview of the main libraries used.

* **Beautiful Soup:** a Python package for parsing HTML and XML documents. All the scraping activities have been performed thanks to this library. 
* **spaCy:** an open-source software library for advanced natural language processing. We trained our model with spaCy with the aim of recipes' ingredients normalization and named entity extraction. 
* **Kafka-python:** Python client for the Apache Kafka distributed stream processing system. We used this library as a communication layer with our Kafka cluster.
* **Neo4j GraphDatabase:** we used this library in order to communicate with our Neo4j graph database instance.

## Redis
Redis is an open source in-memory data structure store, used as a database, cache and message broker. We used Redis, in particular during the cleaning / normalization phase of the ingredients as layer of persistency to store the intermediate processing steps output.
Each key-value pair represents, in the "key" component, the string to be processed, input of the specific processing phase; the "value" component represents the output of that computation. Several processing steps can be easily correlated and sequenced one after the other. Starting from a raw input string (a raw ingredient of a recipe, in our case), it is possible to reconstruct the processing chain thanks to a sequence of queries with the appropriate keys (e.g. the output of the first query becomes the input of the next one).

## TODO

## Bash Script

## Neo4J

Why the choice of a graph database? Based on the data available and based on the final purposes of the project, we felt that a type of Database based on an internal representation in the form of an Entity-Relationship model was the most correct for our needs. In fact, a peculiarity of a Graph Database (GDB) is to save nodes and relationships in memory in the same way, and therefore to query relationships is an efficient operation. 
Being motivated by the goal, in the first place, to create a map of the recipes and ingredients of Italian cuisine, also on a regional basis, it was therefore necessary to implement an atomic breakdown of our initial data, consisting only in recipes. After identifying the main entities of our E-R model, the creation of relationships between these atomic elements was a simple operation that helped us in all subsequent actions. 

To these elements more about the meaning of the domain context, our choice was also supported by a series of tools inherent in Neo4j that helped us in its integration within our pipeline. Specifically, here are the tools that were used:

* APOC library;
* Neo4j Streams - Sink: Kafka → Neo4j
* Neo4j Graph Data Science Library
* Cypher query language

This is the E-R model we implemented in Neo4j, taking the data from Kafka cluster:
![E-R Map](https://user-images.githubusercontent.com/55547136/90525557-b0ad7a80-e16f-11ea-95ea-afd2a5671d40.PNG)


## Git

## MORE?