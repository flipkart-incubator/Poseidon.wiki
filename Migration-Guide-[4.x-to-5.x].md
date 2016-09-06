# Migration Guide - 4.x to 5.x

1. Poseidon 5.x uses log4j2 instead of logback. Hence logging configuration files (for both service and access logs) have to be migrated from logback format to log4j format. A sample access log configuration file can be found [here](https://github.com/flipkart-incubator/Poseidon/blob/master/log4j-access/src/test/resources/log4j-access.xml).