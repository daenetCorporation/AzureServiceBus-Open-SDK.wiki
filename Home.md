## Welcome to the Azure Service Bus-Open-SDK   :)

This is a lightweight .NET Core library, which provides messaging support Microsoft Azure Service Bus platform. 
By using of this library you can do standard message operations for Queues, Topics, Subsription and EventHub entities.
By using of this library you can implement messaging applications which run on Windows Desktop, UWP, Windows Phone, HoloLens, Xbox One and any other .NET Core compatible platform.

The API is aligned to Azure Service Bus (Desktop) SDK and implements transport providers for HTTP/S and AMQP.
HTTP/S transport is natively implemented in this SDK. AMQP transport provider used in this SDK is based on [Amqp Lite] (See also [on git](https://github.com/Azure/amqpnetlite)).


## Build Environment

### How to setup Build Environment?

1. Download and Install .Net Core. Details [here](https://www.microsoft.com/net/core#windows)(https://www.microsoft.com/net/core#windows)
 
2. Create credentials.json file and paste your Service Bus Connection String under SbConnectionString name, for example
`{`
  `"SbConnectionString": "Your Connection String with manage rights"; `
`}`

3. That credentials.json file should be in binary (bin\Debug\netcoreapp1.0) folder as well as in project.
Right now, the project build does not copy that file from project root to bin folder. This is why it should be copied manually.
4. Reading connection string from Setting class and stored in its Properties EndPoint.

### How to create a nuget package?

### How to reference nuget package?

## Samples

### How to send message to Queue?

* Create a Queue Client with connection string, Queue path and Protocol.
* Create Message with Properties, key and value.
* Send Message using Queue Client. For example, send Message with integer value 

`public void SendToQueueUsingAmqp_Int32()`
`{`
   `QueueClient client = QueueClient.FromConnectionString(Settings.EndPoint, path, protocol);`
   `string key = "test";`
   `int value = 12345;`
   `Message msg = new Message ("Sample message")`
      `{`
       `Properties = { { key, value} }`
      `};`
      `client.Send(msg).Wait();`
`}`

Similarly, send message to Queue using  Amqp and HTTP protocols and value Double, Float, Object, Message Body, Message Id and so on

### How to read message from Queue?

* Create a Queue Client with connection string, Queue path and Protocol.
* Give Receive Mode (ReceiveAndDelete,PeekLock).
* Example

`Public void ReadMessageFromQueue()`
`{`
  `QueueClient client = QueueCli-ent.FromConnectionString(Settings.EndPoint, path, protocol);`
  `while (true)`
            `{`
                `var rcvMessage = client.Receive(ReceiveMode.ReceiveAndDelete);`
                `if (rcvMessage == null)`
                    `break;`
            `}`
`}`

### How to send message to topic?

* Create a Topic Client with connection string, Topic path and Protocol.
* Create Message with Properties, key and value.
* Send Message using Topic Client. For example, send Message with integer value 

`public void SendToTopicUsingHttp_Int32()`
        `{`
            `TopicClient topicClient = TopicCli-ent.FromConnectionString(Settings.EndPoint, topicName, protocol);`
            `string key = "test";`
            `int value = 12345;`
            `Message msg = new Message("Sample message")`
            `{`
                `Properties = { { key, value } }`
            `};`
            `topicClient.Send(msg).Wait();`
      `}`

Similarly, send message to Topic using Amqp and HTTP protocols with value Double, Float and so on. 

### How to receive message from Subscription ?

* Create a Subscription Client with connection string, Topic path, Subscription name and Protocol.
* Give Receive Mode (ReceiveAndDelete,PeekLock).
* Example

`Public void ReceiveMessageFromSubscription()`
`{`
` SubscriptionClient client = SubscriptionClient.FromConnectionString(Settings.EndPoint, topicName, subName, protocol);`
            `while (true)`
            `{`
                `Message rcvMessage = client.Receive(ReceiveMode.ReceiveAndDelete);`
                `if (rcvMessage == null)`
                    `break;`
            `}`
`}`

### How to send message to EventHub?

* Create an Event Hub Client with connection string, Event Hub path and Protocol.
* Create Message with Properties, key and value.
* Send Message using Event Hub Client. For example, send Message using Http protocol

`public void SendToEventHubUsingHttp()`
        `{`
            `EventHubClient eventHubClient = `
`EventHubClient.FromConnectionString(Settings.EndPoint,eventHubName, protocol);`
            
            `string key = "test";`
            `int value = 12345;`
            `Message msg = new Message("Sample message")`
            `{`
                `Properties = { { key, value } }`
            `};`

            `eventHubClient.Send(msg).Wait();`
        `}`

Similarly, send Message to Event Hub using Amqp protocols. 

### How to Abandon and Complete message?
**Abandon Message**
* Create a Queue Client with connection string, Queue path and Protocol.
* Abandon the message with Queue Client.
* Example 

` public void RcvAbandonFromQueueUsingHttp()`
        `{`
            `QueueClient client = QueueClient.FromConnectionString(Settings.EndPoint, path, protocol);`
            `var rcvMsg = client.Receive(ReceiveMode.PeekLock);`
            `client.Abandon(rcvMsg);`
            `rcvMsg = client.Receive(ReceiveMode.PeekLock);`
        `}`

**Complete Message**
* Create a Queue Client with connection string, Queue path and Protocol.
* Complete the message with Queue Client.
* Example 

`public void RcvCompleteFromQueueUsingHttp()`
        `{`
            `QueueClient client = QueueClient.FromConnectionString(Settings.EndPoint, path, protocol);`
            `var rcvMsg = client.Receive(ReceiveMode.PeekLock);`
            `client.Complete(rcvMsg);`
            `rcvMsg = client.Receive(ReceiveMode.PeekLock);`
        `}`
### How to select protocol?


