# Here are the available parameters that can be set for your config file:

[logHawkConfig.properties](https://github.com/roliveira1986/LogHawk/blob/master/src/main/resources/logHawkConfig.properties)

## LogHawkConfig

**logsToMonitor**
* * this setting is a comma separated list of values that should contain the logs you intend to monitor
* * * for Windows files do remember to include \\ instead of single \ , for Unix paths with / work as expected.
> logsToMonitor=C:\\messages.log,C:\\Program Files\\Word\\log.txt 


**scanInterval**
* * interval scanning/watching the updates for the files in milliseconds, example below to check every 2 seconds
> scanInterval=2000


***
## KafkaConfig
**kafkaServers**
* * Comma separated list of server:port entries for your kafka broker, example:
> kafkaServers=host1:9092,host2:9092


**kafkaTopic**
* * topic that you are publishing to in Kafka, if you require multiple topics you need to run for now multiple instances of the app
> kafkaTopic=myTopic


***


## Filters

* Filters should be declared under the [Filters] section, following the format filter.X where x is the next number available for your filter.
> filter.0=contains,catalina

> filter.1=regex,\.\*NullPointer\.\*

> filter.2=startsWith,//


### Types of Filters

**contains**

* * The contains filter, will check if a log line contains a specific value that is specified in the config , in the example bellow it checks if the line contains the value "catalina". The value need to match EXACTLY the one you put into the config file.

> filter.0=**contains**,**catalina**

**regex**

* * This filter allows for regex checks on each log line, this is not the most recommend one as regex can be slower than contains and startsWith options, so use with caution, example below checks if a line has the word Nullpointer. Note that you will also need to escape the regex characters such as . and * as per example below:
> filter.1=regex,\.\*NullPointer\.\*

**startsWith**
* * This filter checks if a log line startWith a certain value, it needs to EXACTLY match the start of the line for it to return true. Example config:
> filter.2=startsWith,//