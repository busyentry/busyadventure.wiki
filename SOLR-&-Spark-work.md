1) A sample diagram I recently designed for a large project as the architect/dev lead/programmer. I blurred out the actual service names in order to make it not business sensitive..

![](https://www.drivehq.com/file/DFPublishFile.aspx/FileID3742580876/Key7qhxosotoxhd/CIDSolr.jpg)


2) First all I'm not a SOLR expert. Not sure what defines an expert though :). It's just another distributed search engine/data storage with it's own query language/REST etc..

3) I have worked on the installation, configuration and designing schemas of SOLR Cloud

4) I have also designed and coded REST services in Java that bridge the Apps and SOLR. Why? SOLR Cloud doesn't have 

     a. a data security model that meet our requirements (such as role/user permission based data access control)

and  b. JOINs (at least with the version 6 at the time my project kicked off)

5) I understand how SOLR Cloud works as well as when/why to use or not to use it

6) I have created collections that hold millions records of finance data such as portfolios/funds/products/crm and retail related records. Majority of them are feed to search text-boxes or selection controls or dynamic queries in many web apps, with/without spellchecks. I also lead the team who developed those web apps (in angular 1 & 2). The web apps along with the SOLR Cloud serve up to 300K online users.

7) As for Spark, I haven't spent lots of time on it yet. I have only built POCs in Scala running off Spark processing data in Hadoop HDFS as well as Cassandra. The outputs are either stored in Hadoop or Cassandra. 
