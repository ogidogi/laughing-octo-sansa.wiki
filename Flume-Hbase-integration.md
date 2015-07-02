### Flume: Stream Kafka messages to HBase
As there're no needs in custom event processing logic, it's prefer to use source-less Apache Flume configuration in conjunction with Kafka Channel (provided since Flume 1.6.0 release) and Flume HBase Sink. 

Simple example how-to run Flume Agent with particular configuration below. Note, you could use `Cloudera Manager GUI -> Flume Configuration` for the same purpose.  
```Shell
flume-ng agent -n flume1 -c conf -f ./kafka-examples/src/main/resources/flume.properties -Dflume.root.looger=DEBUG,console
```

Refer to [flume.properties](https://github.com/ogidogi/laughing-octo-sansa/blob/master/kafka-examples/src/main/resources/flume.properties) for details. Kafka topic and HBase table with correlated column family should exist (check out [scripts](https://github.com/ogidogi/laughing-octo-sansa/tree/master/tools/scripts) folder for helpers). 

Consider to use Flume interceptor/selector mechanism in case of custom event processing inside Flume workflow.

### Useful links
* [Cloudera Flafka blogpost](http://blog.cloudera.com/blog/2014/11/flafka-apache-flume-meets-apache-kafka-for-event-processing/)
* [Flume Kafka Channel Config](https://flume.apache.org/FlumeUserGuide.html#kafka-channel)
* [Flume HBase Sink Config](https://flume.apache.org/FlumeUserGuide.html#hbasesinks)