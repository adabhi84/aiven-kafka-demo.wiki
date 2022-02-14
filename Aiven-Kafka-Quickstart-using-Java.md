# This tutorial walk through steps by steps to use Aiven Kafka managed services.

### 1. Set up Aiven for Apache Kafka Managed Services
### 2. Write a Java Client to produce and consume messages to/from topic.
### 3. Integrations from Kafka => InfluxDB => Grafana.
### 4. Metrics and Monitoring of Aiven Apache Kafka Services

# Getting Started
Aiven services are managed in the [Aiven web console](https://console.aiven.io/) . When you first log in to the console with your email address and password, you will see the Services view, which shows you all the services in the currently selected project.

## Create a new Aiven for Apache Kafka service:
1. Select Kafka as the service type. You can also select the version that you want to use.
![image](https://user-images.githubusercontent.com/99628441/153811844-b2d15396-4e68-4afe-a8c6-92368008b048.png)
2. Select the cloud provider and region that you want to run your service on.
![image](https://user-images.githubusercontent.com/99628441/153811902-bed1aa00-13af-4704-9305-48a4fe1c5ecb.png)
3. Select a service plan. This defines how many servers and what kind of memory, CPU, and disk resources are allocated to your service.
![image](https://user-images.githubusercontent.com/99628441/153812050-11d8a106-441a-461e-82b9-5e49301791c6.png)
4. Enter a name for your service. A random name is provided by default, but you can enter a more recognizable name to distinguish it from other services.
![image](https://user-images.githubusercontent.com/99628441/153812121-5a26417c-3f5f-42d3-9d57-b555068d993c.png)
5. Click Create Service under the summary on the right side of the console. This brings you back to the Services view. Your new service is listed with a status indicator to show that it is being created.
![image](https://user-images.githubusercontent.com/99628441/153812223-3430a4a6-aa76-40fc-a980-31a6f50ad7b9.png)
6. While your service is being built, you can visit the Service overview page and see the status change from REBUILDING to RUNNING.
![image](https://user-images.githubusercontent.com/99628441/153812496-1618080d-583d-4f9c-aaf8-ea3587f3165a.png)

Now we have created the managed kafka service on aiven platform which is ready to serve us.

## Create a new topic on kafka service which was created above
1. Click on the kafka service which was created above from service overview page.
![image](https://user-images.githubusercontent.com/99628441/153812949-6e18fba6-c213-4a3f-bafb-9ef263f556cb.png)
2. Go to topics tab and provide topic name and click on Add Topic. This will create a topic on kafka cluster with default config.
![image](https://user-images.githubusercontent.com/99628441/153813082-e2526f67-2dc0-4dd5-915b-10a4c8d38934.png)
3. You can see the new topic which was created above in the list.
![image](https://user-images.githubusercontent.com/99628441/153813262-f24ae858-19a4-483e-ab01-7687b48eae63.png)

## How to connect to your Aiven for Apache Kafka service and publish a few messages to topic
**Pre-requisite:**
* Keystore (client.keystore.p12) and truststore (client.truststore.jks) are properly created. For details, see [our article on configuring Java SSL to access Kafka](https://developer.aiven.io/docs/products/kafka/howto/keystore-truststore)

**Steps:**
1. Create and run the [Producer program](https://github.com/adabhi84/aiven-kafka-demo/blob/main/Producer.java) using SSL authentication which will publish the json message to topic.
![image](https://user-images.githubusercontent.com/99628441/153830698-f88bf895-e202-483d-bc95-ed4125b2c1fa.png)
2. Once the above program has been run, it would have published the below json message to kafka topic.
![image](https://user-images.githubusercontent.com/99628441/153826390-573ed279-bebf-44d9-a099-7e476ee012f0.png)
3. Create and run the [Consumer program](https://github.com/adabhi84/aiven-kafka-demo/blob/main/Consumer.java) using SSL authentication which will consume the json messages from topic and dump the details to console.
![image](https://user-images.githubusercontent.com/99628441/153831097-6572d132-fd77-452f-8d31-22a39c6d1353.png)
4. Once the above program has been run, it would have consumed the published json message from kafka topic.
![image](https://user-images.githubusercontent.com/99628441/153831386-f0e7b14c-0763-49e5-8db7-9efb003c9c5a.png)

## Integrations and Observability
## Metrics integration from kafka to InfluxDB to Grafana
1. Go to your kafka service and then go to Metrics tab and then click on Enable Metrics Integration.
![image](https://user-images.githubusercontent.com/99628441/153835119-5cf09a9b-e4d6-4832-918f-2991c83a204e.png)
2. Click on New Service and Select New Influx service from dropdown. Click Continue.
![image](https://user-images.githubusercontent.com/99628441/153835360-782aaaac-7d00-452b-9c82-d1f66c600da4.png)
3. Select Service provider,Region,Service Plan and then provide the service name and then click on create and enable.

## Create a new Aiven Grafana Service for observability and metrics monitoring.
1. Select Grafana as the service type,Service provider,Region,Service Plan and then provide the service name and then click on create service.
![image](https://user-images.githubusercontent.com/99628441/153833980-f96be327-3a48-41e8-b9b6-7ff9ed28c730.png)


## Set up dashboard in Grafana
1. Click on the grafana service which was created above.
2. Click on the Service URI from overview tab.
3. Copy userid and password from overview tab.
4. Login to Grafana portal.
![image](https://user-images.githubusercontent.com/99628441/153836323-7422b687-fdb5-4be4-a67a-4fb9f0e552e3.png)
5. Now you can see the various metrics of our kafka services.
![image](https://user-images.githubusercontent.com/99628441/153846060-662e9c8c-fbb0-4bf0-aa8e-659e46ac1bda.png)
![image](https://user-images.githubusercontent.com/99628441/153846156-c062e5ad-9f4b-4801-bb6a-e4e002aa93f2.png)
![image](https://user-images.githubusercontent.com/99628441/153846207-843e4825-b6dd-4f42-8854-454c9d0f4bda.png)










