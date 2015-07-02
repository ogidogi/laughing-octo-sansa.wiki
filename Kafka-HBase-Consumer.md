### Stream Kafka messages into HBase

There're 2 ways to consume offsets directly from Kafka:
* [Simple Consumer](https://cwiki.apache.org/confluence/display/KAFKA/0.8.0+SimpleConsumer+Example)
* [High Level Consumer](https://cwiki.apache.org/confluence/display/KAFKA/Consumer+Group+Example)

The High Level Consumer is provided to abstract most of the details of consuming events from Kafka. At the same time, SimpleConsumer implementation provides greater control over partition consumption than Consumer Groups give you (control offsets, custom transaction logic, etc).

Simple Consumer HBase implementation is presented in [HBaseExample.java](https://github.com/ogidogi/laughing-octo-sansa/blob/master/kafka-examples/src/main/java/com/test/kafka/examples/consumer/HBaseExample.java) class. Just package it in jar or run directly from favorite IDE.

Kafka/HBase objects should exist before run (check out [scripts](https://github.com/ogidogi/laughing-octo-sansa/tree/master/tools/scripts) folder for helpers).