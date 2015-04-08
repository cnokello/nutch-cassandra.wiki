Welcome  

This entry is meant for me. However, nothing prohibits you from using it.

I set out on a pet project whose core functionality is data analytics. This involves collecting data from a myriad sources. The web is, without a doubt, a major source. So, naturally, the first way to amass data cheaply and first is crawling targetted websites. And which platform fits the bill better than Apache Nutch!!! Nutch is a very mature project with a very wide user base. I've used Nutch before. So, choosing it was a no-brainer.

As I collect data across the web, I need storage for the collected data before any processing is performed on it. Kafka would work perfectly for this. However, I want to keep this data in its raw form for posterity. Well, what better way to keep this data than a database. I don't know how big this data will grow but I want a solution that is flexible and won't have to be replaced as more data is gathered. This rules relational databases out as they are very poor at this kind of thing. My two options are to either to use plain file system or a NoSQL database. I go for the latter. The reasons are obvious; a query API, platform independence, among others. I've always been in love with Cassandra. So, it was the natural choice for me. My love for Cassandra aside, check out these performance benchmarks: https://www.datastax.com/wp-content/uploads/2013/02/WP-Benchmarking-Top-NoSQL-Databases.pdf. It might be biased a little bit. But I'm sure it's not by far as this list of Cassandra users can attest: http://planetcassandra.org/companies/.

Directed Acyclic Graph is a processing and programming paradigm that fits ETL tasks perfectly. I wanted a database that I can stream new records from. My DAG framework of choice is Spark. If you didn't know, Spark is an in-memory processing frameowk on steroids. Comparing it to competition is like comparing Kenyan locomotive train of the 60s with the current day Japanese bullet train;) Kidding;) But don't forget to check Spark's white papers at https://spark.apache.org/research.html. And check some of it's competitors: MapReduce and Storm. Well, those are the only open source competitors. I'm a sucker for open source. So, don't ask me about the proprietary ones. Well, I'm told some of the big guns are embracing Spark, too. There's this presentation by IBM a friend sent me about text analytics on Apache Spark. Check it out at http://spark-summit.org/wp-content/uploads/2014/07/IBM-Text-Analytics-on-Apache-Spark-Bhatia-Thitte.pdf.

Now, what I've done in this repo is minimally modify Nutch configuration to make it use Apache Cassandra for the persistence of crawled data. This is simple given that Nutch 2 uses Gora persistence framework. 

I've created a one line script that initates crawling. Well, it's only suitable test crawls.  

For some reason, I find Nutch documentation a little scanty. But their user group is a very good place to get help if you are stuck. There are quite a number of wiki entries on the project's website at http://nutch.apache.org.

Apache Cassandra has documentation galore! You can start with the http://cassandra.apache.org or go to http://planetcassandra.org or http://datastax.com.

After checking out this code, you may want to refer to setting up nutch from source distribution from the Nutch's installation page at https://wiki.apache.org/nutch/NutchTutorial.

Some version compatibility issues arise. As of this time, Nutch 2.3 works with Cassandra 2.0.2. Adding Solr into the mix; Solr 4.8.1. Check Nutch's website for this info. Don't take the advice for granted! You may run into hard to debug issues.

Happy web crawling:)