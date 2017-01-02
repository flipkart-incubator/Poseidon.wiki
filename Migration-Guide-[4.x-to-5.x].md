# Migration Guide - 4.x to 5.x

1. Poseidon 5.x uses log4j2 instead of logback. Hence logging configuration files (for both service and access logs) have to be migrated from logback format to log4j format. A sample access log configuration file can be found [here](https://github.com/flipkart-incubator/Poseidon/blob/master/log4j-access/src/test/resources/log4j-access.xml).

 1.1 Configuration:getLogbackAccessPath() is renamed to Configuration::getAccessLogConfigFilePath(). Configuration::isAccessLogEnabled() can be used to enable/disable access log dynamically.

 1.2 Exclude all logback from application dependencies as log4j2 replaces logback.

2. To avoid serialization and de-serialization within runtime, TaskHandler's execute() and TaskRequestWrapper's contracts were changed in phantom 3.x. Hence params is a ```Map<String, Object>``` instead of ```Map<String, String>```. If there are any custom TaskHandlers written within application, signature has to be changed.

3. 5xx errors from HTTP upstreams are treated as hystrix command failures. This has two implications

 3.1 An upstream service having two endpoints might throw 5xx for one endpoint but not for other endpoint. Hence if both are wrapped in same hystrix command, repeated failures in one API endpoint might result in open circuit for both end points. Hence its imperative to wrap these two calls in different hystrix commands. Basically define two TaskHandler beans for these commands.

 3.2 5xx logging is already done by framework. Hence application doesn't need to log 5xx service failures (say from within DataSource).

4. AbstractDataSource and AbstractFilter no longer have getId(), getName(), getVersion(), getDescription() and getShortDescription() methods. Therefore, all DataSources and Filters need to have @Name, @Version and @Description annotations to provide meta information about the respective classes. This is enforced to fail startup if any such class is missing these annotations.

5. AbstractDataType has been removed. Every class extending AbstractDataType needs to implement DataType instead, please use @Name, @Version and @Description to provide meta information about the classes.

6. maxConnections is no more supported in SinglePoolHttpTaskHandler. This is rather automatically inferred from concurrency.