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
1. Create and run the producer program using SSL authentication which will publish the json messages to topic.

`package com.aiven.kafka.publisher;

import com.google.gson.Gson;
import org.apache.kafka.clients.producer.KafkaProducer;
import org.apache.kafka.clients.producer.ProducerRecord;
import org.apache.kafka.clients.producer.RecordMetadata;

import java.time.ZoneOffset;
import java.time.ZonedDateTime;
import java.time.format.DateTimeFormatter;
import java.util.Properties;
import java.util.UUID;
import java.util.concurrent.Future;

public class Producer {

    public static void main(String[] args) {
        Properties props = new Properties();
        props.put("bootstrap.servers", "anant-aiven-demo-macquarie-d507.aivencloud.com:26411");
        props.put("security.protocol", "SSL");
        props.put("ssl.truststore.location", "client.truststore.jks");
        props.put("ssl.truststore.password", "test123");
        props.put("ssl.keystore.type", "PKCS12");
        props.put("ssl.keystore.location", "client.keystore.p12");
        props.put("ssl.keystore.password", "test123");
        props.put("ssl.key.password", "test123");
        props.put("key.serializer",
                "org.apache.kafka.common.serialization.StringSerializer");
        props.put("value.serializer",
                "org.apache.kafka.common.serialization.StringSerializer");
        Agreement agreement = new Agreement();
        agreement.setAgreementId(UUID.randomUUID());
        agreement.setAgreementName("ISDA Master");
        agreement.setAgreementType("OTC");
        agreement.setAgreementStatus("Preparation");
        agreement.setCounterPartyLongName("Goldman Sachs LLC");
        agreement.setCreated(ZonedDateTime.now(ZoneOffset.UTC).format(DateTimeFormatter.ISO_INSTANT));
        KafkaProducer<String, String> producer = new KafkaProducer<>(props);
        String jsonString = new Gson().toJson(agreement);
        System.out.println(jsonString);
        Future<RecordMetadata> tt =  producer.send(new ProducerRecord<>("anant-demo-topic", jsonString));
        System.out.println(tt);
        producer.close();
        System.out.println("Completed");
    }
}
`

