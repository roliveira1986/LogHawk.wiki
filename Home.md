**Welcome to the LogHawk wiki!**

# Getting Started

**Pre-requisites:**
* JAVA 11 installed
* A Kafka cluster for you to connect and test 
 * * Example on [How to create a simple Kafka Cluster](https://dev.to/nimrodresulta/install-kafa-to-raspberry-pi-4-43hp)

To run a local version of LogHawk you can download the latest build JAR from the link below:

[LogHawk-1.0-SNAPSHOT.jar](https://github.com/roliveira1986/LogHawk/blob/master/target/LogHawk-1.0-SNAPSHOT.jar)

You will also need a copy of the configuration file : 

[LogHawk Config Example](https://github.com/roliveira1986/LogHawk/blob/master/src/main/resources/logHawkConfig.properties)

For more information on how to configure it, follow this link -> [How To configure LogHawk](https://github.com/roliveira1986/LogHawk/wiki/How-to-Configure-LogHawk)

Now to run it locally you can simply execute the JAR and provide the configuration file localtion as first argument to the app, example:

> java -jar LogHawk-1.0-SNAPSHOT.jar logHawkConfig.properties