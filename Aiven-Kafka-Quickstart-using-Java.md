This tutorial walk through steps by steps to use Aiven Kafka managed services  and How to set up a producer and consumer in Java to test your Aiven for Apache Kafka service.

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
![image](https://user-images.githubusercontent.com/99628441/153816006-daec1de0-7abc-4bc7-a9d0-068775b8fb22.png)
2. Once the above program has been run, it would have published the below json message to kafka topic.
![image](https://user-images.githubusercontent.com/99628441/153816508-248194dd-2958-4f78-86dc-810d5e3fd7bf.png)
3. Now let's go to aiven web console and check the message.
4. Navigate to your kafka service and then go to topics tab.
5. Go and click on **Apache Kafka Rest**(First Menu Item) for your topic from topics list.
![image](https://user-images.githubusercontent.com/99628441/153816990-077b8158-c9aa-470d-aa83-4bb6f2ae96b9.png)
6. Now filter the messages by filter criteria. Change the format from binary to json,Max Byte to 1024 and click on Fetch Messages button. In this example we are using specific filter criteria but you can use any filter criteria depends on your use case.
![image](https://user-images.githubusercontent.com/99628441/153818891-eba3438b-34d1-4109-82a2-14e4d45b7835.png)
7. Now we can see that message has been published which we can view from aiven web console.
![image](https://user-images.githubusercontent.com/99628441/153819275-83037f9f-6aa2-4c6f-8736-d5a6eea4a2a8.png)




