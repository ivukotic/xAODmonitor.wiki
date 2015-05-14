# Welcome to the xAODmonitor wiki!

## xAODcollector
xAODcollector consists of two flume instances. The first flume instance collects information sent by each ATLAS analysis job, stores it in HDFS, log files and sends to flume instance at CERN, where it stores it in HDFS and indexes it in ElasticSearch.

The flume instance at University of Chicago source listens for JSON messages on port hadoop-dev.mwt2.org:18090.
It stores logs in /var/log/xAODcollector, and in HDFS: /user/ivukotic/xAODcollector/. Information is send as AVRO to CERN flume instance listening on port 18091.

The UofC instance can be monitored here: http://hadoop-dev.mwt2.org:34545/metrics 
