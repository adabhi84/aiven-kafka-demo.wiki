This tutorial walk through steps by steps to use Aiven Kafka managed services  and How to set up a producer and consumer in Java to test your Aiven for Apache Kafka service.

# Getting Started
Aiven services are managed in the [Aiven web console](https://console.aiven.io/) . When you first log in to the console with your email address and password, you will see the Services view, which shows you all the services in the currently selected project.

Create a new Aiven for Apache Kafka service:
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

